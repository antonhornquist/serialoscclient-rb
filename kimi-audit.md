What this repo does: This Ruby library discovers monome grids and arcs, sends them Open Sound Control (OSC) messages, and routes button, encoder, and tilt events to application callbacks. I assumed one musician or developer running one Ruby process with a few devices, including hot-plugging; I did not assume a multi-user server.

## Must fix

1. **Normal discovery and connection send to a nil host** (`lib/serialoscclient.rb:L1811-1815`)
   - **What this is:** Every discovery, notification, and device-configuration request goes through `pr_send_message`.
   - **Problem:** The default host is stored in `h`, but `OSC::Client.new` receives the original `host`. Normal calls omit `host`, so they pass `nil` instead of `"127.0.0.1"`; discovery and `connect` therefore fail instead of reaching serialoscd.
   - **Fix:** Change the constructor argument to `h`.
   - **If we skip it:** The main discovery and connection flow cannot work with the documented default settings.

2. **Legacy grids crash while being cleared** (`lib/serialoscclient.rb:L1511-1517`)
   - **What this is:** Legacy setup routes the grid and clears its LEDs.
   - **Problem:** `16.each` is not valid Ruby, so `led_all` raises `NoMethodError`. Autoconnect calls this during legacy setup.
   - **Fix:** Use `num_cols.times` and `num_rows.times` for the two loops.
   - **If we skip it:** None of the four legacy setup methods can complete with autoconnect enabled.

3. **Legacy button input crashes and legacy responders reject the device** (`lib/serialoscclient.rb:L215-224`, `lib/serialoscclient.rb:L1833-1834`)
   - **What this is:** Legacy `/monome/press` messages should reach `GridKeyFunc`.
   - **Problem:** The receiver reads undefined `osc_address`, causing `NameError`. After that is fixed, `device.class == SerialOSCGrid` still rejects `LegacySerialOSCGrid`, so its responders never fire.
   - **Fix:** Compare `msg.address` with `'/monome/press'`, and use `device.is_a?(device_type)` for the class check.
   - **If we skip it:** Legacy grids cannot deliver button events even after their LED crash is fixed.

4. **Tilt callbacks raise instead of running** (`lib/serialoscclient.rb:L690-699`)
   - **What this is:** A routed grid forwards tilt events to the client’s `tilt_action`.
   - **Problem:** It passes undefined `state` as a sixth argument. Every tilt event raises `NameError` when a tilt callback is installed.
   - **Fix:** Call `@tilt_action.call(self, n, x, y, z)`.
   - **If we skip it:** Applications cannot use tilt input.

5. **Encoder key injection is dispatched as rotation** (`lib/serialoscclient.rb:L454-456`)
   - **What this is:** `do_enc_key_action` lets callers inject an encoder-button event.
   - **Problem:** It dispatches `'/enc/delta'`. `EncDeltaFunc` receives the press as a rotation, while `EncKeyFunc` receives nothing.
   - **Fix:** Dispatch `'/enc/key'`.
   - **If we skip it:** Tests and callers using this helper trigger the wrong application action.

6. **Arc size matching uses a nil class instance variable** (`lib/serialoscclient.rb:L633-652`, `lib/serialoscclient.rb:L833-835`)
   - **What this is:** Clients can request an arc with a specific encoder count.
   - **Problem:** `enc_matches_spec` reads class-level `@enc` instead of its `enc` argument. For example, `enc_spec: 2` raises `NoMethodError` on `nil.num_encs`.
   - **Fix:** Compare `enc_spec` with `enc.num_encs`.
   - **If we skip it:** Only `:any` works; size-specific arc clients crash during routing.

7. **Three grid LED APIs send the wrong operation or crash** (`lib/serialoscclient.rb:L1191-1193`, `lib/serialoscclient.rb:L1272-1278`)
   - **What this is:** These methods draw rows, columns, and level maps.
   - **Problem:** `led_row` calls undefined `yto_i`; `led_col` sends `/grid/led/row`; class-level `led_level_map` calls `led_level_set` with an array as one LED’s brightness.
   - **Fix:** Use `y.to_i`, `/grid/led/col`, and `grid.led_level_map` respectively.
   - **If we skip it:** Common drawing operations either crash or alter the wrong LEDs.

8. **Client tilt control cannot call the grid correctly** (`lib/serialoscclient.rb:L904-910`, `lib/serialoscclient.rb:L1304-1306`)
   - **What this is:** Clients expose methods to enable and disable tilt sensors.
   - **Problem:** The client methods omit the required sensor number `n`, causing `ArgumentError`. Direct grid calls instead pass booleans to `state.to_i`, which Ruby booleans do not provide.
   - **Fix:** Accept and forward `n` in both client methods, and send `state ? 1 : 0` in `tilt_set`.
   - **If we skip it:** Neither public tilt-control path works.

9. **A lost discovery response removes working devices** (`lib/serialoscclient.rb:L503-525`, `lib/serialoscclient.rb:L1674-1700`)
   - **What this is:** Hot-plug handling refreshes the complete device list over UDP, which does not guarantee delivery.
   - **Problem:** No response within 0.5 seconds produces an empty list, which the client treats as proof that every device was removed. One dropped request can disconnect and unroute all active hardware.
   - **Fix:** Make add-triggered refreshes non-destructive; rely on remove notifications for removals, or confirm an empty result before disconnecting devices.
   - **If we skip it:** Ordinary packet loss can stop a performance and clear the current device state.

## Should fix

10. **There are no tests for any hardware-facing behavior** (`test/tc_serialoscclient.rb:L1-98`)
    - **What this is:** The suite tests only `ProcList` and dependants; discovery, routing, events, and OSC output are untested.
    - **Problem:** Findings 1–9 are small mistakes that a fake OSC client and fake messages would catch without hardware.
    - **Fix:** Add focused tests for default-host sends, OSC addresses and arguments, legacy input, tilt and encoder callbacks, and arc matching. Keep the existing helper tests.
    - **If we skip it:** These paths can break again without any test failing.

11. **Removing a SimpleController raises** (`lib/serialoscclient.rb:L56-76`)
    - **What this is:** `SimpleController#remove` should unregister its observer.
    - **Problem:** It calls undefined `model` instead of `@model`, so every removal raises `NameError` and leaves the observer registered.
    - **Fix:** Use `@model.remove_dependant(self)` and add one remove/notify test.
    - **If we skip it:** Observer cleanup fails and old controllers remain strongly referenced.

12. **A removed callback can skip the next callback for the same event** (`lib/serialoscclient.rb:L102-110`)
    - **What this is:** `ProcList` stores event responders and invokes them in order.
    - **Problem:** It iterates the live `@array`; if the first responder frees itself, deletion shifts the next responder into the current position and iteration skips it.
    - **Fix:** Iterate `@array.dup` and test a responder that removes itself during dispatch.
    - **If we skip it:** Unrelated handlers intermittently miss events when another handler cleans itself up.

13. **Repeated client setup has no teardown and retains process-wide state** (`lib/serialoscclient.rb:L187-202`, `lib/serialoscclient.rb:L359-360`, `lib/serialoscclient.rb:L1665-1671`)
    - **What this is:** Clients, responders, and the OSC server are stored globally.
    - **Problem:** `free_all` frees clients but does not clear devices, connected devices, standalone responders, tracking, or the server. Long-lived consoles and test runs that reinitialize the library keep stale state and threads.
    - **Fix:** Add one teardown that stops tracking, frees clients and responders, clears device lists, and closes the server if osc-ruby supports it.
    - **If we skip it:** Reinitialization can route stale devices and retain callbacks that applications believe were released.

## Nice to have

14. **Grid and arc default-device code is duplicated** (`lib/serialoscclient.rb:L368-406`, `lib/serialoscclient.rb:L1083-1225`, `lib/serialoscclient.rb:L1363-1447`)
    - **What this is:** Grid and arc classes repeat default selection, fallback initialization, and class-level forwarding.
    - **Problem:** The duplicated forwarding already hid the `led_level_map` mistake, and future fixes must be made twice.
    - **Fix:** Reuse the existing device-list predicates in one small default-selection helper; fix forwarding mistakes before considering any larger merge.
    - **If we skip it:** Device-specific behavior remains harder to check and easier to change inconsistently.

15. **Unreferenced support code adds public surface without a caller** (`lib/serialoscclient.rb:L44-46`, `lib/serialoscclient.rb:L79-83`, `lib/serialoscclient.rb:L533-535`)
    - **What this is:** `Object#release`, `TestDependant`, and `pr_lookup_device_by_port` have no references anywhere in the repository.
    - **Problem:** They must still be maintained; the first two also extend global classes for no demonstrated use.
    - **Fix:** Delete them after confirming downstream users do not call the public methods.
    - **If we skip it:** The compatibility burden remains, but there is no runtime failure.

Verdict: Fix the default-host send and legacy setup crash first, then repair event routing and LED commands; this is not healthy yet.

Lean: about -9 lines, -0 dependencies possible.

Not checked: Ruby and osc-ruby are not installed, so I could not run the suite or execute reproductions. I did not test real grids, arcs, serialoscd, UDP timing, or JRuby. I read every tracked source, test, build, and documentation file; `mistral-audit.md` is untracked and was not treated as project source.
