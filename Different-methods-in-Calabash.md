# Different methods in Calabash
These do not include identical methods.

## Keyboard
### iOS
Method name | Android equivalent
--- | --- 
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
--- | --- 
hide_soft_keyboard | `dismiss_ipad_keyboard` None for iPhones?
press_user_action_button [opt :action_name] | `tap_keyboard_action_key`. (I think that `keyboard_enter_char('Return')` is weird)
press_back_button [] | How are physical keyboard handled on iOS?
press_button [:key] | ^
press_down_button [] | ^
press_enter_button [] | ^
press_left_button [] | ^
press_menu_button [] | ^
press_right_button [] | ^
press_up_button [] | ^
enter_text [:uiquery, :text, :options] | None apparently?

# Device environment detection

## Keyboard
### iOS
Method name | Android equivalent
--- | --- 
ios5? [] | Obviously none
ios6? [] | ^
ios7? [] | ^
ios8? [] | ^
ipad? [] | ^
iphone? [] | ^
iphone_4in? [] | ^
iphone_5? [] | ^
iphone_app_emulated_on_ipad? [] | ^
ipod? [] | ^
simulator? [] | None. Could we introduce? 

However, should we introduce utility methods like `os`?