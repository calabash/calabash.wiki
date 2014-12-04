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
clear_text_in [:query_string, :options] | None. Calabash-iOS needs proper text clearing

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
ensure_ipad_emulation_1x [:opts]  | ^
ensure_ipad_emulation_scale [:scale, :opts]  | ^
device_family_iphone? [] | ^
simulator? [] | None. Could we introduce? 

However, should we introduce utility methods like `os`? (Major, minor)

## Waiting
### iOS
Method name | Android equivalent
--- | --- 
wait_for_condition [:options] | none
wait_for_element_does_not_exists [:element_query, :options] | Spelling mistake in iOS.
wait_for_no_network_indicator [:options] | It isn't possible in Android
wait_for_none_animating [:options] | Could be possible (we have a branch)
wait_for_transition [:done_queries, :check_options, :animation_options] | I don't think this is possible

### Android
Method name | iOS equivalent
--- | --- 
wait_for_activity [:activity_name, :options] | Does iOS have a similar app structure?
wait_for_element_does_not_exist [:uiquery, :options] | iOS has a spelling mistake
wait_for_text [:text, :options] | No such method
wait_for_text_to_disappear [:text, :options] | ^

## Orientation
### iOS
Method name | Android equivalent
--- | --- 
device_orientation [:force_down] | I don't think we can mess with the accelerometer 
status_bar_orientation [] | What is this?
landscape? [] | Nothing. We could probably introduce one
portrait? [] | ^
rotate_home_button_to [:dir] | What is this?
rotation_candidates [] | ^
home_direction [] | ^


### Android
Method name | iOS equivalent
--- | --- 


## Assertions
### iOS
Method name | Android equivalent
--- | --- 
should_see_date_picker [:picker_id] | None. This method is a bit weird as it takes a picker id.
assert_map_results [:map_results, :msg] | I don't understand this

### Android
Method name | iOS equivalent
--- | --- 
assert_text [:text, :should_find] | No such method
has_text? [:text] | ^
current_activity [] | Does iOS have a similar app structure?

## Gestures
### iOS
Method name | Android equivalent
--- | --- 
wait_tap [:uiquery, :options] | tap_when_element_exists [:query_string, :options]
tap_point [:x, :y] | None.
touch_hold [:uiquery, :options] | long_press [:query_string, :options]
scroll_to_cell [:options] | None
scroll_to_collection_view_item [:item, :section, :opts] | ^
scroll_to_collection_view_item_with_mark [:mark, :opts] | ^
scroll_to_row_with_mark [:mark, :options] | ^
two_finger_tap [:uiquery, :options] | None directly, but possible with MTG.
touch_transition [:touch_q, :done_queries, :check_options, :animation_options] | None. What is this?
move_wheel [:opts] | None. Is not even supported on iOS 7. Should we remove?
simple_touch [:label, :args] | Deprecated, substitute for `tap_mark`

### Android
Method name | iOS equivalent
--- | --- 
pinch_in [:options] | Technically none
pinch_out [:options] | ^
pan_down [:options] | ^
pan_left [:options] | ^
pan_right [:options] | ^
pan_up [:options] | ^
flick_down [:options] | ^
flick_left [:options] | ^
flick_right [:options] | ^
flick_up [:options] | ^
scroll_down [:options] | ^
scroll_to [:query_string, :options] | None?
scroll_up [:options] | ^
long_press [:query_string, :options] | touch_hold [:uiquery, :options]
long_press_when_element_exists [:query_string, :options] | none.
tap_when_element_exists [:query_string, :options] | wait_tap [:uiquery, :options]
drag [:args] | None
execute_gesture [:multi_touch_gesture] | None

## Queries
### iOS
Method name | Android equivalent
--- | --- 
identifier [:uiquery] | None. I don't really like all these methods to queries. Consider implementing [Feature #2](https://github.com/calabash/calabash/wiki/Possible-Features#feature-2---query-results-as-classes)
escape_uia_string [:string] | at the moment this is an alias for `escape_quotes` which Calabash-Android has
q [:uiquery, :args] |  Shorthand alias for `query`. We don't have this in Calabash-Android. I sorta like it
raw_map [:query, :method_name, :method_args] | What is this? 
prepare_query_options [:uiquery, :options] | ^
query_action_with_options [:action, :uiquery, :options] | ^
query_all [:uiquery, :args] | Deprecated. We should remove
query_map [:uiquery, :prop, :args] | Implemented as `query(uiquery,*args).map {|o| o[prop.to_s]}`. Should we remove? It seems like the method `query_result? [:uiquery]` in Calabash-Android
point_from [:query_result, :options] | find_coordinate [:uiquery, :options] right?


### Android
Method name | iOS equivalent
--- | --- 
execute_uiquery [:uiquery] | Private utility method. We should consider making these utility methods more private like scoping them in a non-extended (static?) module (e.g. `Utilities.execute_uiquery`)
find_coordinate [:uiquery, :options] | ^
query_result? [:uiquery] | ^
find_scrollable_view [:options] | This might be useful for our users, however it can lead to timing issues.
find_coordinate [:uiquery, :options] | point_from [:query_result, :options] right?

## Date/time
### iOS
Method name | Android equivalent


### Android
Method name | iOS equivalent


## GPS
### iOS
Method name | Android equivalent


### Android
Method name | iOS equivalent


## App/test-server management 
### iOS
Method name | Android equivalent
stop_test_server [] | `shutdown_test_server` kills the application as well


### Android
Method name | iOS equivalent
uninstall_apps [] | None. How do we (un)install apps on iOS?
update_app [:app_path] | ^
reinstall_apps [] | ^
reinstall_test_server [] | ^
install_app [:app_path]  | ^
connect_to_test_server [] | Deprecated, should be removed.
disconnect_from_test_server [] | ^

## TODO
### iOS
query_string_for_picker [:picker_id]
args_for_change_date_on_picker [:options]
assert_home_direction [:expected]
await_page [:clz, :args]
calabash_exit [:opts]
calabash_info [:msg]
calabash_warn [:msg]
connection []
console_attach []
countdown_mode? [:picker_id]
date_and_time_mode? [:picker_id]
date_mode? [:picker_id]
date_picker_mode [:picker_id]
date_time_from_picker [:picker_id]
debug_logging? []
each_cell [:opts, :block]
each_cell_and_back [:opts, :block]
extract_query_and_options [:uiquery, :options]
find_compatible_recording [:recording_name, :os, :rec_dir, :device, :candidates]
full_console_logging? []
keychain_accounts []
keychain_accounts_for_service [:service]
keychain_clear []
keychain_clear_accounts_for_service [:service]
keychain_delete_password [:service, :account]
keychain_password [:service, :account]
keychain_set_password [:service, :account, :password]
launcher []
load_recording [:recording, :rec_dir]
location_for_place [:place]
locations_for_place [:place]
maximum_date_time_from_picker [:picker_id]
minimum_date_time_from_picker [:picker_id]
no_deprecation_warnings? []
picker [:opts]
picker_set_date_time [:target_dt, :options]
playback_file_directories [:rec_dir]
recording_name_for [:recording_name, :os, :device]
run_loop []
send_app_to_background [:secs]
send_uia_command [:opts]
server_log_level []
set_location [:options]
set_server_log_level [:level]
set_user_pref [:key, :val]
time_mode? [:picker_id]
user_pref [:key]

### Android

####Android#####
(ni) app_to_background [:secs]
clear_app_data []
clear_preferences [:name]
deprecated_actions []
each_item [:opts, :block]
(ni) element_is_not_hidden [:uiquery]
evaluate_javascript [:query_string, :javascript, :opt]
get_preferences [:name]
log [:message]
make_http_request [:options]
(ni) ni []
performAction [:action, :arguments]
perform_action [:action, :arguments]pull [:remote, :local]
push [:local, :remote]
removed_actions []
select_context_menu_item [:view_uiquery, :menu_item_query_string]
select_item_from_spinner [:item_query_string, :options]
select_options_menu_item [:identifier, :options]
set_date [:query_string, :year_or_datestring, :month, :day]
set_default_device [:device]
set_gps_coordinates [:latitude, :longitude]
set_gps_coordinates_from_location [:location]
set_preferences [:name, :hash]
set_time [:query_string, :hour_or_timestring, :minute]
step_deprecated []
url_for [:method]
wake_up []