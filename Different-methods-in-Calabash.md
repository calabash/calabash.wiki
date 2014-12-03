# Different methods in Calabash
These do not include identical methods.

## Keyboard
### iOS
Method name | Android equivalent
--- | --- |
split_keyboard_visible? [] | It is virtually impossible to detect keyboard visibility on Android
keyboard_visible? []  | ^
undocked_keyboard_visible? [] | ^
docked_keyboard_visible? [] | ^
wait_for_keyboard [:opts] | ^
ipad_keyboard_mode [:opts] | ^
await_keyboard [] | ^ (It is deprecated in Calabash-iOS. We should probably remove it)
tap_keyboard_action_key [] | press_user_action_button. However, the Android one can takes an options parameter 
ensure_split_keyboard [] | We cannot detect the state of the keyboard
ensure_undocked_keyboard [] | ^
ensure_docked_keyboard [] | ^
dismiss_ipad_keyboard [] | hide_soft_keyboard

### Android
Method name | iOS equivalent
--- | --- |
