## Tests list:
### Tested:
- [discover_install](#discover_install) -- Successful-test
- [discover_upgrade](#discover_upgrade)
- [dolphin](#dolphin) -- Successful-test
- [firefox](#firefox)
- [package_compatibility_helper]()
- [a11y]()
- [clipboard]()
- [create_file]()
- [drkonqi]()
- [krunner]()
- [panel](#panel)
- [plasma_setup](#plasma_setup) -
- [plasma_welcome](#plasma_welcome)
- [task_switcher](#task_switcher)
- [vaults](#vaults) -- Successful-test

## Test Results
### dolphin -- Successful-test
Test ran successfuly.

#### Note:
Error occuered (on Viktor's setup): Fedora's language was set to "UK English" instead of US English. After changing it to the correct language, test ran successfuly.

---
### discover_install -- Successful-test
#### Note:
Changing the `Install from Flathub` to `Install from Fedora Flatpaks` is needed. After that change, the **test runs sucessfully**

Test failes with error:

```bash
Running tests...
----------------------------------------------------------------------
org.kde.plasma.libdiscover: OdrsReviewsBackend: Fetch ratings: true
adding empty sources model QStandardItemModel(0x55d31e1fb1f0)
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qrc:/qt/qml/org/kde/discover/qml/DiscoverWindow.qml:130:9: Unable to assign int to QVariantList
qt.qml.propertyCache.append: Member focusPolicy of the object CarouselPageIndicator_QMLTYPE_302 overrides a member of the base object. Consider renaming it or adding final or override specifier
kwin_virtualkeyboard: Input method is trying to show itself but without a context. Aborting.

(process:5135): GLib-CRITICAL **: 10:41:08.838: g_error_free: assertion 'error != NULL' failed
qt.qpa.services: Failed to register with host portal QDBusError("org.freedesktop.portal.Error.Failed", "Could not register app ID: Connection already associated with an application ID")
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
  test_01_app_install (__main__.DiscoverTests.test_01_app_install)
This test case installs the kolourpaint application, launches it and uninstalls it. ... 
** (process:5135): WARNING **: 10:41:10.181: Found icon of unknown type 'unknown' in 'system/package/os/ee.ria.qdigidoc4/*', skipping it.

** (process:5135): WARNING **: 10:41:10.182: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.discover.flatpak/*', skipping it.

** (process:5135): WARNING **: 10:41:10.188: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.discover.snap/*', skipping it.

** (process:5135): WARNING **: 10:41:10.233: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.kaichat/*', skipping it.

** (process:5135): WARNING **: 10:41:10.266: Found icon of unknown type 'unknown' in 'system/package/os/io.github.syllo.nvtop/*', skipping it.

** (process:5135): WARNING **: 10:41:10.733: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.mobile.plasmasettings/*', skipping it.

** (process:5135): WARNING **: 10:41:10.958: Found icon of unknown type 'unknown' in 'system/package/os/im.dino.Dino/*', skipping it.

** (process:5135): WARNING **: 10:41:11.514: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.kiten.desktop/*', skipping it.

** (process:5135): WARNING **: 10:41:12.007: Found icon of unknown type 'unknown' in 'system/package/os/org.deepin.calendar/*', skipping it.
qrc:/qt/qml/org/kde/discover/qml/ApplicationsListPage.qml:16:1: QML ApplicationsListPage: Created graphical object was not placed in the graphics scene.

** (process:5135): WARNING **: 10:41:14.733: Found icon of unknown type 'unknown' in 'system/package/os/ee.ria.qdigidoc4/*', skipping it.

** (process:5135): WARNING **: 10:41:14.734: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.discover.flatpak/*', skipping it.

** (process:5135): WARNING **: 10:41:14.737: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.discover.snap/*', skipping it.

** (process:5135): WARNING **: 10:41:14.751: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.kaichat/*', skipping it.

** (process:5135): WARNING **: 10:41:14.759: Found icon of unknown type 'unknown' in 'system/package/os/io.github.syllo.nvtop/*', skipping it.
Found new major release: "45"

** (process:5135): WARNING **: 10:41:15.010: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.mobile.plasmasettings/*', skipping it.
QIODevice::read (QSslSocket): device not open

** (process:5135): WARNING **: 10:41:15.272: Found icon of unknown type 'unknown' in 'system/package/os/im.dino.Dino/*', skipping it.

** (process:5135): WARNING **: 10:41:15.955: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.kiten.desktop/*', skipping it.

** (process:5135): WARNING **: 10:41:16.309: Found icon of unknown type 'unknown' in 'system/package/os/org.deepin.calendar/*', skipping it.
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:19:1: QML ApplicationPage: Created graphical object was not placed in the graphics scene.
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:114:5: QML ReviewsPage: Binding loop detected for property "implicitHeight":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:144:5
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:114:5: QML ReviewsPage: Binding loop detected for property "y":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:122:5
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:114:5: QML ReviewsPage: Binding loop detected for property "implicitHeight":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:144:5
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:691:5: QML AddonsView: Binding loop detected for property "implicitHeight":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:144:5
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:691:5: QML AddonsView: Binding loop detected for property "y":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:122:5
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:114:5: QML ReviewsPage: Binding loop detected for property "y":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:122:5
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:114:5: QML ReviewsPage: Binding loop detected for property "implicitHeight":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:144:5
qrc:/qt/qml/org/kde/discover/qml/ApplicationPage.qml:691:5: QML AddonsView: Binding loop detected for property "implicitHeight":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:144:5
file:///usr/lib64/qt6/qml/org/kde/kirigami/controls/private/PrivateActionToolButton.qml:75:5: QML Binding: Binding loop detected for property "value":
file:///usr/lib64/qt6/qml/org/kde/kirigami/controls/private/PrivateActionToolButton.qml:78:9
ERROR (69.155s)
  test_02_app_uninstall (__main__.DiscoverTests.test_02_app_uninstall)
Uninstall KolourPaint through Discover and then clean up its leftover data. ... skip (0.001s)

======================================================================
ERROR [69.155s]: test_01_app_install (__main__.DiscoverTests.test_01_app_install)
This test case installs the kolourpaint application, launches it and uninstalls it.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/selenium_modular_tests/./discover_install.py", line 54, in test_01_app_install
    install_button = wait.until(
        ec.element_to_be_clickable((AppiumBy.NAME, "Install from Flathub"))
    )
  File "/home/admin/kecolab_project/selenium-webdriver-at-spi/venv/lib64/python3.14/site-packages/selenium/webdriver/support/wait.py", line 146, in until
    raise TimeoutException(message, screen, stacktrace)
selenium.common.exceptions.TimeoutException: Message: 


----------------------------------------------------------------------
Ran 2 tests in 71.420s

FAILED (errors=1, skipped=1)

Generating XML reports...
Session process exited with code 1
```

---
### discover_upgrade
Test failes with error:

```bash
Running tests...
----------------------------------------------------------------------
org.kde.plasma.libdiscover: Plugin "systemdsysupdate-backend" doesn't have the right IID "" expected org.kde.discover.6.8.3.AbstractResourcesBackendFactory
org.kde.plasma.libdiscover: Didn't find any Discover backend!
qrc:/qt/qml/org/kde/discover/qml/DiscoverWindow.qml:130:9: Unable to assign int to QVariantList
org.kde.plasma.libdiscover: OdrsReviewsBackend: Fetch ratings: true
qt.qml.propertyCache.append: Member focusPolicy of the object CarouselPageIndicator_QMLTYPE_276 overrides a member of the base object. Consider renaming it or adding final or override specifier
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
kwin_virtualkeyboard: Input method is trying to show itself but without a context. Aborting.
qt.qpa.services: Failed to register with host portal QDBusError("org.freedesktop.portal.Error.Failed", "Could not register app ID: Connection already associated with an application ID")
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
  test_upgrade (__main__.DiscoverTests.test_upgrade)
Run a full system upgrade. ... qrc:/qt/qml/org/kde/discover/qml/UpdatesPage.qml:40:5: QML OverlaySheet: Binding loop detected for property "y":
qrc:/qt/qml/org/kde/kirigami/templates/OverlaySheet.qml:122:5
kwin_virtualkeyboard: Input method is trying to show itself but without a context. Aborting.

** (process:5922): WARNING **: 10:47:35.117: Found icon of unknown type 'unknown' in 'system/package/os/ee.ria.qdigidoc4/*', skipping it.

** (process:5922): WARNING **: 10:47:35.117: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.discover.flatpak/*', skipping it.

** (process:5922): WARNING **: 10:47:35.120: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.discover.snap/*', skipping it.

** (process:5922): WARNING **: 10:47:35.134: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.kaichat/*', skipping it.

** (process:5922): WARNING **: 10:47:35.143: Found icon of unknown type 'unknown' in 'system/package/os/io.github.syllo.nvtop/*', skipping it.

** (process:5922): WARNING **: 10:47:35.245: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.mobile.plasmasettings/*', skipping it.

** (process:5922): WARNING **: 10:47:35.308: Found icon of unknown type 'unknown' in 'system/package/os/im.dino.Dino/*', skipping it.

** (process:5922): WARNING **: 10:47:35.557: Found icon of unknown type 'unknown' in 'system/package/os/org.kde.kiten.desktop/*', skipping it.

** (process:5922): WARNING **: 10:47:35.819: Found icon of unknown type 'unknown' in 'system/package/os/org.deepin.calendar/*', skipping it.
ERROR (61.070s)

======================================================================
ERROR [61.070s]: test_upgrade (__main__.DiscoverTests.test_upgrade)
Run a full system upgrade.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/selenium_modular_tests/./discover_upgrade.py", line 46, in test_upgrade
    update_button = wait.until(
        ec.element_to_be_clickable((AppiumBy.NAME, "Update All"))
    )
  File "/home/admin/kecolab_project/selenium-webdriver-at-spi/venv/lib64/python3.14/site-packages/selenium/webdriver/support/wait.py", line 146, in until
    raise TimeoutException(message, screen, stacktrace)
selenium.common.exceptions.TimeoutException: Message: 


----------------------------------------------------------------------
Ran 1 test in 63.122s

FAILED (errors=1)

Generating XML reports...
waiting got error - 16, slow gpu or hang?
waiting got error - 16, slow gpu or hang?
Session process exited with code 1
kwin_scene_opengl: Could not delete render time query because no context is current
kwin_scene_opengl: Could not delete render time query because no context is current
```

---
### panel
Task failes with error:

```bash
Running tests...
----------------------------------------------------------------------
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
  test_1_system_tray_present (__main__.PanelTests.test_1_system_tray_present)
The panel must have a system tray, and its arrow must open the tray popup. ... ok (1.356s)
  test_2_task_manager_pinned_apps (__main__.PanelTests.test_2_task_manager_pinned_apps)
The task manager must have the expected apps pinned. ... FAIL (5.978s)
  test_3_launch_dolphin_from_kickoff_search (__main__.PanelTests.test_3_launch_dolphin_from_kickoff_search)
Open the application launcher, search for Dolphin, launch it from the results. ... ok (2.292s)
  test_4_launch_dolphin_from_kickoff_favorite (__main__.PanelTests.test_4_launch_dolphin_from_kickoff_favorite)
Open the application launcher and launch Dolphin from its favorites entry. ... ok (2.761s)
  test_5_launch_dolphin_from_task_manager (__main__.PanelTests.test_5_launch_dolphin_from_task_manager)
Launch Dolphin from its pinned entry in the task manager. ... ok (0.956s)

======================================================================
FAIL [5.978s]: test_2_task_manager_pinned_apps (__main__.PanelTests.test_2_task_manager_pinned_apps)
The task manager must have the expected apps pinned.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/selenium_modular_tests/./panel.py", line 72, in test_2_task_manager_pinned_apps
    self.assertFalse(
    ~~~~~~~~~~~~~~~~^
        missing, f'apps not pinned to the task manager: {", ".join(missing)}')
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: ['Discover'] is not false : apps not pinned to the task manager: Discover

----------------------------------------------------------------------
Ran 5 tests in 14.601s

FAILED (failures=1)

Generating XML reports...
Session process exited with code 1
```

---
### task_switcher
Test failes with error:

```bash
Running tests...
----------------------------------------------------------------------
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
  test_alt_tab_switches_windows (__main__.TaskSwitcherTests.test_alt_tab_switches_windows)
Open two windows, Alt+Tab, and verify focus moves to the other one. ... ERROR (15.755s)

======================================================================
ERROR [15.755s]: test_alt_tab_switches_windows (__main__.TaskSwitcherTests.test_alt_tab_switches_windows)
Open two windows, Alt+Tab, and verify focus moves to the other one.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/selenium_modular_tests/./task_switcher.py", line 60, in test_alt_tab_switches_windows
    WebDriverWait(self.driver2, 10).until(
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^
        _has_active_window, message='Alt+Tab did not move focus to window 2')
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/admin/kecolab_project/selenium-webdriver-at-spi/venv/lib64/python3.14/site-packages/selenium/webdriver/support/wait.py", line 146, in until
    raise TimeoutException(message, screen, stacktrace)
selenium.common.exceptions.TimeoutException: Message: Alt+Tab did not move focus to window 2


----------------------------------------------------------------------
Ran 1 test in 17.888s

FAILED (errors=1)

Generating XML reports...
Session process exited with code 1
kwin_scene_opengl: Could not delete render time query because no context is current
kwin_scene_opengl: Could not delete render time query because no context is current
```

### vaults -- Successful-test

Test ran successfuly.

---
### firefox
Test fails with error:

```bash
Running tests...
----------------------------------------------------------------------
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
[2] Sandbox: CanCreateUserNamespace() clone() failure: EPERM

(process:10456): dbind-WARNING **: 11:23:57.754: AT-SPI: Unable to open bus connection: Failed to connect to socket /run/user/1000/at-spi2-VHU6Y3/socket: No such file or directory
  test_plasma_integration_installed_and_enabled (__main__.FirefoxTests.test_plasma_integration_installed_and_enabled)
The Plasma Integration add-on must be installed and enabled in Firefox. ... FAIL (120.059s)

======================================================================
FAIL [120.059s]: test_plasma_integration_installed_and_enabled (__main__.FirefoxTests.test_plasma_integration_installed_and_enabled)
The Plasma Integration add-on must be installed and enabled in Firefox.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/selenium_modular_tests/./firefox.py", line 47, in test_plasma_integration_installed_and_enabled
    self.assertIsNotNone(
    ~~~~~~~~~~~~~~~~~~~~^
        addon, f'{ADDON_ID} was not installed within {INSTALL_TIMEOUT}s of launch')
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: unexpectedly None : plasma-browser-integration@kde.org was not installed within 120s of launch

----------------------------------------------------------------------
Ran 1 test in 126.091s

FAILED (failures=1)

Generating XML reports...
Exiting due to channel error.
Exiting due to channel error.
Exiting due to channel error.
Exiting due to channel error.
Exiting due to channel error.
Exiting due to channel error.
Session process exited with code 1
```

---
### plasma_welcome
Test fails with error:

```bash
Running tests...
----------------------------------------------------------------------
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
  test_alt_tab_switches_windows (__main__.TaskSwitcherTests.test_alt_tab_switches_windows)
Open two windows, Alt+Tab, and verify focus moves to the other one. ... ERROR (15.755s)

======================================================================
ERROR [15.755s]: test_alt_tab_switches_windows (__main__.TaskSwitcherTests.test_alt_tab_switches_windows)
Open two windows, Alt+Tab, and verify focus moves to the other one.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/selenium_modular_tests/./task_switcher.py", line 60, in test_alt_tab_switches_windows
    WebDriverWait(self.driver2, 10).until(
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^
        _has_active_window, message='Alt+Tab did not move focus to window 2')
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/admin/kecolab_project/selenium-webdriver-at-spi/venv/lib64/python3.14/site-packages/selenium/webdriver/support/wait.py", line 146, in until
    raise TimeoutException(message, screen, stacktrace)
selenium.common.exceptions.TimeoutException: Message: Alt+Tab did not move focus to window 2


----------------------------------------------------------------------
Ran 1 test in 17.888s

FAILED (errors=1)

Generating XML reports...
Session process exited with code 1
kwin_scene_opengl: Could not delete render time query because no context is current
kwin_scene_opengl: Could not delete render time query because no context is current
```

### plasma_setup
Test fails with error:

```bash

Running tests...
----------------------------------------------------------------------
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"

======================================================================
ERROR [0.000s]: setUpClass (__main__.PlasmaSetupTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/selenium_modular_tests/tests/not_used/./plasma_setup.py", line 25, in setUpClass
    options.set_capability("app", str(find_pid_on_atspi_bus('plasma-setup')))
                                      ~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^
  File "/home/admin/selenium_modular_tests/tests/not_used/lib/sut/atspi.py", line 21, in find_pid_on_atspi_bus
    raise RuntimeError(f'"{app_name}" did not appear on the AT-SPI bus within {timeout}s')
RuntimeError: "plasma-setup" did not appear on the AT-SPI bus within 10s

----------------------------------------------------------------------
Ran 0 tests in 10.490s

FAILED (errors=1)

Generating XML reports...
Session process exited with code 1
kwin_scene_opengl: Could not delete render time query because no context is current
```

---
### clipboard


```bash
Running tests...
----------------------------------------------------------------------
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
qt.accessibility.atspi: AtSpiAdaptor::applicationInterface does not implement "GetApplicationBusAddress" "/org/a11y/atspi/accessible/root"
error: app/org.kde.kwrite/x86_64/master not installed

======================================================================
ERROR [0.000s]: setUpClass (__main__.ClipboardTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/selenium_modular_tests/tests/not_used/./clipboard.py", line 25, in setUpClass
    self.kwrite, pid = flatpak.launch(KWRITE_APP_ID, 'kwrite')
                       ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/admin/selenium_modular_tests/tests/not_used/lib/sut/flatpak.py", line 11, in launch
    pid = find_pid_on_atspi_bus(atspi_name, timeout)
  File "/home/admin/selenium_modular_tests/tests/not_used/lib/sut/atspi.py", line 21, in find_pid_on_atspi_bus
    raise RuntimeError(f'"{app_name}" did not appear on the AT-SPI bus within {timeout}s')
RuntimeError: "kwrite" did not appear on the AT-SPI bus within 30s

----------------------------------------------------------------------
Ran 0 tests in 30.372s

FAILED (errors=1)

Generating XML reports...
Session process exited with code 1
```

# All test files
The tested files, were chosen by the developers to be tested, as they mainly run applications. There are quite more tests in the repository with most of them testing also the system, like booting, rebooting, logging into the user, etc.
For the overview there is a list of all modules of the repository.
## common
Os tests
- basic_test.py - tests if there was any problem with the booting process
- bootup.py - boots the system
- network.py - tests if everything with the network is working
- reboot.py
- shutdown.py

## kdelinux
app
- discover_install.py
- discover_upgrade.py
- dolphin.py
- firefox.py
- package_compatibility_helper.py

desktop
- a11y.py
- clipboard.py
- create_file.py
- drkonqi.py
- krunner.py
- panel.py
- plasma_setup.py
- plasma_welcome.py
- secret_service.py
- secret_service_persistence_get.py
- secret_service_persistence_set.py
- task_switcher.py
- vaults.py

ssdm
- sddm_password_login.py - (not sure) tests the login process

system
- collect_logs.py
- collect_logs.openqa.py
- desktop_session_services.py
- logout.py
- polkit_rules.py
- snapper.py
- system_development.py
- verify_upgrade.py

system_settings
- configure_automatic_login.py
- default_applications.py
