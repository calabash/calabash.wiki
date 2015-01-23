### Removed

* check_element_does_not_exist [:query]
* check_element_exists [:query]
* check_view_with_mark_exists [:expected_mark]
* element_does_not_exist [:uiquery]
* element_exists [:uiquery]



### Kept

* fail [:msg, :options]
* handle_error_with_options [:ex, :timeout_message, :screenshot_on_error]
* html [:q]
 - We should probably remove this method. Having various utility methods to extract data from a result seems wrong in an OO language. See [Feature #2](https://github.com/calabash/calabash/wiki/Possible-Features#feature-2---query-results-as-classes)
* macro [:txt]
* map [:query, :method_name, :method_args]
* page [:clz, :args]
* query [:uiquery, :args]
* screenshot [:options]
* screenshot_and_raise [:msg, :options]
* screenshot_and_retry [:msg, :block]
* screenshot_embed [:options]
* scroll_to_row [:uiquery, :number]
* server_version []
* set_text [:uiquery, :txt]
 - This method has been deprecated in Calabash-Android and Calabash-iOS. We should probably remove it.
* shutdown_test_server []
* until_element_does_not_exist [:uiquery, :opts]
* until_element_exists [:uiquery, :opts]
* view_with_mark_exists [:expected_mark]
* wait_error [:msg]
* wait_for [:options_or_timeout, :block]
* wait_for_elements_do_not_exist [:elements_arr, :options]
* wait_for_elements_exist [:elements_arr, :options]
* wait_poll [:opts, :block]
* when_element_exists [:uiquery, :opts]
* xamarin_test_cloud? []

####Not implemented#####
* cell_swipe [:options]
 - Cell swipe is not implemented in Calabash-Android and it does not seem to be working for iOS 7+? @jmoody is that true. We should probably remove it.
* done []
 - Alias for `tap_keyboard_action_key` in Calabash-iOS. Not implemented in Calabash-Android. We should probably alias it to `press_user_action_button`for Android?
* interpolate [:recording, :options]
 - Playback stuff. We *could* add it to Calabash-Android. Does this work for iOS 7+?
* label [:uiquery]
 - Returns the accessibilityLabel for iOS. Not implemented in Calabash-Android. Same as `html`, we should probably change to [Feature #2](https://github.com/calabash/calabash/wiki/Possible-Features#feature-2---query-results-as-classes)
* playback [:recording, :options]
 - Playback stuff. See above.
* record_begin []
 - Playback stuff. See above.
* record_end [:file_name]
 - Playback stuff. See above.
* rotate [:dir]
 - Not implemented in Calabash-Android. We should probably implement it.

####Different#####
* backdoor [:sel, :arg] - backdoor [:method_name, :arguments, :options]
 - Is there a fundamental difference between Obj-C and Java here? Yes, we should add receiver to both APIs. We can't use the AppDelegate for iOS in Swift
* classes [:uiquery, :args] - classes [:query_string, :args]
 - They are the same, just with a different parameter name. We should probably change to [Feature #2](https://github.com/calabash/calabash/wiki/Possible-Features#feature-2---query-results-as-classes)
* clear_text [:uiquery] - clear_text [:options]
 - This methods was changed in Calabash-Android. For Calabash-Android: `clear_text` clears the text in the currently focused view. ´clear_text_in` clears the text in a specified view. Calabash-iOS should adopt the way it's done in Calabash-Android.
* double_tap [:uiquery, :options] - double_tap [:query_string, :options]
 - Identical but named differently.
* flash [:uiquery, :args] - flash [:query_string]
 - Identical but takes `args` for iOS. Why is that?
* flick [:uiquery, :delta, :options] - flick [:query_string, :direction, :options]
 - Calabash-iOS should adopt the gesture syntax of Calabash-Android.
* http [:args] - http [:path, :data, :options]
* keyboard_enter_char [:chr, :opts] - keyboard_enter_char [:character, :options]
 - Identical but parameters are differently named.
* keyboard_enter_text [:text] - keyboard_enter_text [:text, :options]
 - Identical but parameters are differently named.
* load_playback_data [:recording_name, :options] - load_playback_data [:recording, :options]
* pan [:from, :to, :options] - pan [:query_string, :direction, :options]
 - Calabash-iOS should adopt the gesture syntax of Calabash-Android.
* pinch [:in_out, :options] - pinch [:query_string, :direction, :options]
 - Calabash-iOS should adopt the gesture syntax of Calabash-Android.
* scroll [:uiquery, :direction] - scroll [:query_string, :direction]
 - Identical but parameters are differently named.
* start_test_server_in_background [:args] - start_test_server_in_background [:options]
 - Identical but parameters are differently named.
* swipe [:dir, :options] - swipe [:query_string, :options]
 - Calabash-iOS should adopt the gesture syntax of Calabash-Android.
* tap_mark [:label, :args] - tap_mark [:mark, :args]
 - Identical but parameters are differently named.
* touch [:uiquery, :options] - touch [:query_string, :options]
 - Identical but parameters are differently named.
* wait_for_element_exists [:element_query, :options] - wait_for_element_exists [:uiquery, :options]
 - Identical but parameters are differently named.