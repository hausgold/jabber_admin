### next

* TODO: Replace this bullet point with an actual description of a change.

### 3.3.0 (28 December 2026)

* Added Ruby 4.1 support ([#37](https://github.com/hausgold/jabber_admin/pull/37))

### 3.2.0 (26 December 2026)

* Upgraded the `webmock` gem to 6.0 and the `vcr` gem to 6.4 ([#36](https://github.com/hausgold/jabber_admin/pull/36))

### 3.1.0 (28 September 2026)

* Upgraded the simplecov gem to 1.3 ([#35](https://github.com/hausgold/jabber_admin/pull/35))

### 3.0.0 (18 September 2026)

* Switched from the rest-client to the http gem ([#34](https://github.com/hausgold/jabber_admin/pull/34))

### 2.10.0 (27 August 2026)

* Corrected some RuboCop glitches ([#33](https://github.com/hausgold/jabber_admin/pull/33))

### 2.9.0 (20 May 2026)

* Corrected some RuboCop glitches ([#32](https://github.com/hausgold/jabber_admin/pull/32))

### 2.8.0 (4 May 2026)

* Dropped Ruby 3.x and Rails <8.1 support ([#31](https://github.com/hausgold/jabber_admin/pull/31))

### 2.7.0 (18 February 2026)

* Dropped 3rd-level gem dependencies which are not directly used
  by this gem ([#30](https://github.com/hausgold/jabber_admin/pull/30))

### 2.6.0 (28 January 2026)

* Dropped Rails 7.1 support ([#29](https://github.com/hausgold/jabber_admin/pull/29))

### 2.5.0 (19 January 2026)

* Corrected some Rubocop glitches

### 2.4.0 (7 January 2026)

* Upgraded to Ubuntu 24.04 on Github Actions ([#28](https://github.com/hausgold/jabber_admin/pull/28))
* Migrated to hausgold/actions@v2 ([#27](https://github.com/hausgold/jabber_admin/pull/27))

### 2.3.0 (26 December 2025)

* Added Ruby 4.0 support ([#26](https://github.com/hausgold/jabber_admin/pull/26))
* Dropped Ruby 3.2 and Rails 7.1 support ([#25](https://github.com/hausgold/jabber_admin/pull/25))

### 2.2.0 (19 December 2025)

* Migrated to a shared Rubocop configuration for HAUSGOLD gems ([#24](https://github.com/hausgold/jabber_admin/pull/24))

### 2.1.0 (24 October 2025)

* Added support for Rails 8.1 ([#23](https://github.com/hausgold/jabber_admin/pull/23))

### 2.0.0 (28 June 2025)

* Corrected some RuboCop glitches ([#21](https://github.com/hausgold/jabber_admin/pull/21))
* Drop Ruby 2 and end of life Rails (<7.1) ([#22](https://github.com/hausgold/jabber_admin/pull/22))

### 1.6.1 (21 May 2025)

* Corrected some RuboCop glitches ([#19](https://github.com/hausgold/jabber_admin/pull/19))
* Upgraded the rubocop dependencies ([#20](https://github.com/hausgold/jabber_admin/pull/20))

### 1.6.0 (30 January 2025)

* Added all versions up to Ruby 3.4 to the CI matrix ([#18](https://github.com/hausgold/jabber_admin/pull/18))

### 1.5.1 (17 January 2025)

* Added the logger dependency ([#17](https://github.com/hausgold/jabber_admin/pull/17))

### 1.5.0 (12 January 2025)

* Switched to Zeitwerk as autoloader ([#16](https://github.com/hausgold/jabber_admin/pull/16))

### 1.4.0 (3 January 2025)

* Raised minimum supported Ruby/Rails version to 2.7/6.1 ([#15](https://github.com/hausgold/jabber_admin/pull/15))

### 1.3.4 (15 August 2024)

* Just a retag of 1.3.1

### 1.3.3 (15 August 2024)

* Just a retag of 1.3.1

### 1.3.2 (9 August 2024)

* Just a retag of 1.3.1

### 1.3.1 (9 August 2024)

* Added API docs building to continuous integration ([#14](https://github.com/hausgold/jabber_admin/pull/14))

### 1.3.0 (8 July 2024)

* Moved the development dependencies from the gemspec to the Gemfile ([#12](https://github.com/hausgold/jabber_admin/pull/12))
* Dropped support for Ruby <2.7 ([#13](https://github.com/hausgold/jabber_admin/pull/13))

### 1.2.0 (24 February 2023)

* Added support for Gem release automation

### 1.1.0 (18 January 2023)

* Bundler >= 2.3 is from now on required as minimal version ([#11](https://github.com/hausgold/jabber_admin/pull/11))
* Dropped support for Ruby < 2.5 ([#11](https://github.com/hausgold/jabber_admin/pull/11))
* Dropped support for Rails < 5.2 ([#11](https://github.com/hausgold/jabber_admin/pull/11))
* Updated all development/runtime gems to their latest
  Ruby 2.5 compatible version ([#11](https://github.com/hausgold/jabber_admin/pull/11))

### 1.0.5 (20 January 2022)

* Added support for the predefined command `get_room_affiliations` ([#10](https://github.com/hausgold/jabber_admin/pull/10))
* Added the top-level helper `JabberAdmin.room_exist?` to determine whether
  a room exists or not ([#10](https://github.com/hausgold/jabber_admin/pull/10))

### 1.0.4 (11 November 2021)

* Added support for the predefined command `destroy_room`

### 1.0.3 (15 October 2021)

* Migrated to Github Actions
* Migrated to our own coverage reporting
* Added the code statistics to the test process

### 1.0.2 (12 May 2021)

* Corrected the GNU Make release target
* Corrected the empty arguments check

### 1.0.1 (13 October 2020)

* Gracefully handle a missing vCard when a vCard field is queried ([#7](https://github.com/hausgold/jabber_admin/pull/7))

### 1.0.0 (13 October 2020)

* All `JabberAdmin` errors `[UnknownCommandError, CommandError, RequestError]`
  now ship the response object correctly (was always set to `nil` previously)
  ([#6](https://github.com/hausgold/jabber_admin/pull/6))
* Improved the default exceptions messages with the response body ([#6](https://github.com/hausgold/jabber_admin/pull/6))
* Added support for setting/fetching vCard details (`JabberAdmin.set_vcard`,
  `JabberAdmin.get_vcard`) ([#6](https://github.com/hausgold/jabber_admin/pull/6))
* Dropped support for Ruby <2.5 ([#6](https://github.com/hausgold/jabber_admin/pull/6))
* Added some versioning helpers (eg. `JabberAdmin.version`)

### 0.2.0 (14 May 2018)

* [BC] The configuration has changed
  * `api_host` => `url`, we require now the full base URL of the REST API, this
    allows custom mod_http_api paths (See: https://bit.ly/2rBxatJ)
  * `admin` => `username`, we want to be use common sense API client jargon
    here
* We support from now on predefined AND freestyle commands on the `JabberAdmin`
  module
* We support from now on bang and non-bang command variants (for both
  predefined and freestyle commands) which allows the client to use builtin
  error handling or not
* [BC] Previously only bang variants were possible, without response checking,
  look out for more exceptions when you migrate
* New predefined commands:
  * muc_register_nick
  * send_stanza_c2s
  * set_nickname
  * set_presence
* The documentation was greatly improved
* The testcases were rewritten and tested with VCR against a real ejabberd
  server (18.01)

### 0.1.4 (23 January 2018)

* Added support for predefined commands
  * ban_account
  * create_room
  * create_room_with_opts
  * register
  * registered_users
  * restart
  * send_direct_invitation
  * send_stanza
  * set_room_affiliation
  * subscribe_room
  * unregister
  * unsubscribe_room
