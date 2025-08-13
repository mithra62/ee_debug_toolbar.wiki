## 2.1.1
*Released August 13th, 2025*
- Fixes: Settings Generates Error on JS Views [#122](https://github.com/mithra62/ee_debug_toolbar/issues/122)
- Fixes: Duplicate Templates in Panel [#121](https://github.com/mithra62/ee_debug_toolbar/issues/121)

## 2.1.0
*Released August 12th, 2025*
- Adds: Ability to remove specific config values from Config panel 
- Adds: `display_member_ids` config override to allow setting the Toolbar to only show based on `member_id` [#118](https://github.com/mithra62/ee_debug_toolbar/issues/118)
- Adds: `visibility` config override to set the Toolbar to only display under specific `REQ` domains [#119](https://github.com/mithra62/ee_debug_toolbar/issues/119)
- Adds: `disable_internal_debugger` config override to suppress the internal debugger when/if the Toolbar should be suppressed
- Change: Email logging to break email(s) up into `.html`, `.txt`, and `.log` for more details and nuance [#107](https://github.com/mithra62/ee_debug_toolbar/issues/107)
- Change: Cookie output to break up domain [#114](https://github.com/mithra62/ee_debug_toolbar/issues/114)
- Fixed: issue with config overrides [#111](https://github.com/mithra62/ee_debug_toolbar/issues/111)
- Fixed: Hotdog theme
- Fixed: Error with `file_get_contents` not existing [#104](https://github.com/mithra62/ee_debug_toolbar/issues/104)



## 2.0.1 (Beta 1)
*Released February 17th, 2024*
- Fixed: Migration(s) and `getExtensionClass()` error [#100](https://github.com/mithra62/ee_debug_toolbar/issues/100)
- Fixed: Missing `eedt_init_settings` Hook [#101](https://github.com/mithra62/ee_debug_toolbar/issues/101)

## 2.0.0 (Beta 1)
*Released February 15th, 2024*
- Adds: Abstract Cache Path [#95](https://github.com/mithra62/ee_debug_toolbar/issues/95)
- Adds: Warn on Non Super Admin Access [#97](https://github.com/mithra62/ee_debug_toolbar/issues/97)
- Change: Renamed Add-on colloquial name to `eedt` to save keystrokes [#89](https://github.com/mithra62/ee_debug_toolbar/issues/89)
- Change: `SELF` => `EESELF` Constant use [#94](https://github.com/mithra62/ee_debug_toolbar/issues/89)
- Change: All EE hooks use `eedt_*` prefix instead of `ee_debug_toolbar_*` 
- Fixed: Issue with Error Extension and uninstalled Toolbar [#91](https://github.com/mithra62/ee_debug_toolbar/issues/91)
- Fixed: Issue with EE Pro Conflicting with Toolbar [#90](https://github.com/mithra62/ee_debug_toolbar/issues/90)
- Fixed: Channel Form incompatibility [#96](https://github.com/mithra62/ee_debug_toolbar/issues/96)

## 2.0.0 (Alpha 3)
*Released January 21st, 2024*
- Add Warning for Debug Mode On Settings [#87](https://github.com/mithra62/ee_debug_toolbar/issues/87)
- Move Garbage Collection to Service [#86](https://github.com/mithra62/ee_debug_toolbar/issues/86)
- Move XML Library to Service [#85](https://github.com/mithra62/ee_debug_toolbar/issues/85)
- Add Large Query Sub Panel[#82](https://github.com/mithra62/ee_debug_toolbar/issues/82)
- Tabs all the Things! [#81](https://github.com/mithra62/ee_debug_toolbar/issues/81)
- Open Up to Non Super Admin [#78](https://github.com/mithra62/ee_debug_toolbar/issues/78)
- Lock Down Panel ACT[#77](https://github.com/mithra62/ee_debug_toolbar/issues/77)
- Let Panel objects declare visibility [#69](https://github.com/mithra62/ee_debug_toolbar/issues/69)
- In Depth Template(s) List [#73](https://github.com/mithra62/ee_debug_toolbar/issues/73)
- Merge Perf Alerts into Core [#72](https://github.com/mithra62/ee_debug_toolbar/issues/72)
- Extension Acts to Module Acts [#68](https://github.com/mithra62/ee_debug_toolbar/issues/68)
- Error Log Panel [#76](https://github.com/mithra62/ee_debug_toolbar/issues/76)

## 2.0.0 (Alpha 2)
*Released January 3rd, 2024*
- Refactors codebase to modern standards (namespaces, PSR12, strict typing, etc)
- Adds Email Panel
- Adds Error Handler Panel
- Removes Log Viewer
- Changes Copyright Panel to list Add-on devs
- Updates jQuery to 3.7.1 from 1.8.2

## 2.0.0 (Alpha 1)
*Released October 18th, 2023*
- Gets basic working with EE7

## 1.0.0 (RC1)
*Released March 22, 2013*
- Initial Release

