# SSH connect to VM
Set up ssh connection to VM.

## [SOLUTION]

Creating connection to VM through ssh.\
After connection is established, running the script requires a `WAYLAND_DISPLAY` environment variable as well.

First lookup the active `WAYLAND_DISPLAY` using:
```bash
ls -al "$SDG_RUNTIME_DIR"/wayland-*
```
this finds and lists all existing wayland sockets.

Than that active socket can be used when running the script
```bash
WAYLAND_DISPLAY=wayland-1 KWIN_PID="$(pgrep -n kwin_wayland)" TEST_WITH_CLEAN_HOME=0 TEST_WITH_VIDEO_RECORDER=0 selenium-webdriver-at-spi-run python3 <test_script>.py
```
- `WAYLAND_DISPLAY=wayland-1` Will tell applications to connect to a Wayland compositor listening on `wayland-1`.
- `KWIN_PID="$(pgrep -n kwin_wayland)"` Gets the kwin_wayland PID.
- `TEST_WITH_CLEAN_HOME=0` The script runs without creating an internal home directory (which can be problematic)
- `TEST_WITH_VIDEO_RECORDER=0` Turns off video recording while the script runs.  

---  
## Error
Tried running selenium script through ssh connection using: 
```bash
KWIN_PID="$(pgrep -n kwin_wayland)" TEST_WITH_CLEAN_HOME=0 TEST_WITH_VIDEO_RECORDER=0 selenium-webdriver-at-spi-run python3 okular-sus.py
```

Resulting in not being able to run the test.
(On the VM's screen I saw a crash report, saying okular crashed.)

[Okular Crash report](#okular-crash)

The failed selenium run:
```bash
KWIN_PID="$(pgrep -n kwin_wayland)" TEST_WITH_CLEAN_HOME=0 TEST_WITH_VIDEO_RECORDER=0 selenium-webdriver-at-spi-run python3 okular-sus.py 
I, [2026-12-16T16:08:45.313671 #4103]  INFO -- : Installing dependencies
/usr/bin/pip3
I, [2026-12-16T16:08:45.894390 #4103]  INFO -- : using existing dbus session
I, [2026-12-16T16:08:45.949680 #4103]  INFO -- : not up yet
 * Serving Flask app 'selenium-webdriver-at-spi.py'
 * Debug mode: off
I, [2026-12-16T16:08:46.456478 #4103]  INFO -- : starting test ["python3", "okular-sus.py"]
qt.qpa.xcb: could not connect to display 
qt.qpa.plugin: From 6.5.0, xcb-cursor0 or libxcb-cursor0 is needed to load the Qt xcb platform plugin.
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vkkhrdisplay, vnc, wayland-brcm, wayland-egl, wayland, xcb.

Traceback (most recent call last):
  File "/usr/share/selenium-webdriver-at-spi/selenium-webdriver-at-spi.py", line 237, in on_launched
    raise RuntimeError('Failed to find application on a11y bus within time limit! It either crashed, or was too slow to start, or is stuck.')
RuntimeError: Failed to find application on a11y bus within time limit! It either crashed, or was too slow to start, or is stuck.
E
======================================================================
ERROR: setUpClass (__main__.OkularUsageTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/admin/kecolab_BULME/kecolab-selenium-atspi/okular_tests/okular-sus.py", line 18, in setUpClass
    self.driver = webdriver.Remote(
                  ~~~~~~~~~~~~~~~~^
        command_executor='http://127.0.0.1:4723',
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        options=options
        ^^^^^^^^^^^^^^^
    )
    ^
  File "/home/admin/.local/lib/python3.15/site-packages/appium/webdriver/webdriver.py", line 227, in __init__
    super().__init__(
    ~~~~~~~~~~~~~~~~^
        command_executor=command_executor,
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    ...<3 lines>...
        client_config=client_config,
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    )
    ^
  File "/home/admin/.local/lib/python3.15/site-packages/selenium/webdriver/remote/webdriver.py", line 250, in __init__
    self.start_session(capabilities)
    ~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
  File "/home/admin/.local/lib/python3.15/site-packages/appium/webdriver/webdriver.py", line 319, in start_session
    response = self.execute(RemoteCommand.NEW_SESSION, w3c_caps)
  File "/home/admin/.local/lib/python3.15/site-packages/selenium/webdriver/remote/webdriver.py", line 429, in execute
    self.error_handler.check_response(response)
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^
  File "/home/admin/.local/lib/python3.15/site-packages/selenium/webdriver/remote/errorhandler.py", line 232, in check_response
    raise exception_class(message, screen, stacktrace)
selenium.common.exceptions.SessionNotCreatedException: Message: Application was not found on the a11y bus for unknown reasons. It probably failed to register on the bus.


----------------------------------------------------------------------
Ran 0 tests in 10.274s

FAILED (errors=1)
I, [2026-12-16T16:08:56.982570 #4103]  INFO -- : tests done
I, [2026-12-16T16:08:57.012596 #4103]  INFO -- : run.rb exiting false
```

### Okular Crash
The crash report:
```text
           PID: 5111 (okular)
           TID: 5111 (okular)
           UID: 1000 (admin)
           GID: 1000 (admin)
        Signal: 6 (ABRT) si_code: SI_TKILL
     Timestamp: Wed 2026-12-16 16:17:55 CET (7s ago)
  Command Line: /usr/bin/okular
    Executable: /usr/bin/okular
 Control Group: /user.slice/user-1000.slice/session-8.scope
          Unit: session-8.scope
         Slice: user-1000.slice
       Session: 8
     Owner UID: 1000 (admin)
       Boot ID: 24f3b40064094114af6064b7b3a68faa
    Machine ID: c280f2e23b094b8f8329ccc4989dba55
      Hostname: fedora
       Storage: /var/lib/systemd/coredump/core.okular.1000.24f3b40064094114af6064b7b3a68faa.5111.1797434275000000.zst (present)
  Size on Disk: 1.1M
       Package: okular/26.08.3-1.fc45
      build-id: c3e57a3db7823111b99e9c8da5794a774f340988
       Message: Process 5111 (okular) of user 1000 dumped core.
                
                Module libuuid.so.1 from rpm util-linux-2.42.4-1.fc45.x86_64
                Module libxcb-util.so.1 from rpm xcb-util-0.4.1-10.fc45.x86_64
                Module libxkbcommon-x11.so.0 from rpm libxkbcommon-1.13.1-4.fc45.x86_64
                Module libICE.so.6 from rpm libICE-1.1.2-5.fc45.x86_64
                Module libSM.so.6 from rpm libSM-1.2.5-5.fc45.x86_64
                Module libX11-xcb.so.1 from rpm libX11-1.8.13-3.fc45.x86_64
                Module libxcb-xkb.so.1 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libxcb-xfixes.so.0 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libxcb-sync.so.1 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libxcb-shm.so.0 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libxcb-shape.so.0 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libxcb-render-util.so.0 from rpm xcb-util-renderutil-0.3.10-10.fc45.x86_64
                Module libxcb-render.so.0 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libxcb-randr.so.0 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libxcb-image.so.0 from rpm xcb-util-image-0.4.1-10.fc45.x86_64
                Module libxcb-icccm.so.4 from rpm xcb-util-wm-0.4.2-10.fc45.x86_64
                Module libxcb-cursor.so.0 from rpm xcb-util-cursor-0.1.6-3.fc45.x86_64
                Module libQt6XcbQpa.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libqxcb.so from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libcbor.so.0.14 from rpm libcbor-0.14.0-3.fc45.x86_64
                Module libcrypt.so.2 from rpm libxcrypt-4.5.2-4.fc45.x86_64
                Module libfido2.so.1 from rpm libfido2-1.17.0-6.fc45.x86_64
                Module libsasl2.so.3 from rpm cyrus-sasl-2.1.28-37.fc45.x86_64
                Module libevent-2.1.so.7 from rpm libevent-2.1.13-1.fc45.x86_64
                Module libunistring.so.5 from rpm libunistring-1.1-12.fc45.x86_64
                Module libgmodule-2.0.so.0 from rpm glib2-2.90.1-1.fc45.x86_64
                Module libpsl.so.5 from rpm libpsl-0.23.1-1.fc45.x86_64
                Module libssh.so.4 from rpm libssh-0.12.2-1.fc45.x86_64
                Module libidn2.so.0 from rpm libidn2-2.3.8-4.fc45.x86_64
                Module libnghttp2.so.14 from rpm nghttp2-1.69.0-6.fc45.x86_64
                Module libngtcp2.so.16 from rpm ngtcp2-1.22.1-3.fc45.x86_64
                Module libngtcp2_crypto_ossl.so.0 from rpm ngtcp2-1.22.1-3.fc45.x86_64
                Module libnghttp3.so.9 from rpm nghttp3-1.19.0-1.fc45.x86_64
                Module libduktape.so.207 from rpm duktape-2.7.0-12.fc45.x86_64
                Module libgio-2.0.so.0 from rpm glib2-2.90.1-1.fc45.x86_64
                Module libcurl.so.4 from rpm curl-8.21.0-12.fc45.x86_64
                Module libgobject-2.0.so.0 from rpm glib2-2.90.1-1.fc45.x86_64
                Module libpxbackend-1.0.so from rpm libproxy-0.5.12-3.fc45.x86_64
                Module libbrotlicommon.so.1 from rpm brotli-1.2.1-1.fc45.x86_64
                Module libresolv.so.2 from rpm glibc-2.44-2.fc45.x86_64
                Module libkeyutils.so.1 from rpm keyutils-1.6.3-8.fc45.x86_64
                Module libkrb5support.so.0 from rpm krb5-1.22.3-1.fc45.x86_64
                Module libcom_err.so.2 from rpm e2fsprogs-1.47.4-2.fc45.x86_64
                Module libk5crypto.so.3 from rpm krb5-1.22.3-1.fc45.x86_64
                Module libkrb5.so.3 from rpm krb5-1.22.3-1.fc45.x86_64
                Module libimobiledevice-glue-1.0.so.0 from rpm libimobiledevice-glue-1.3.2-2.fc45.x86_64
                Module libusbmuxd-2.0.so.7 from rpm libusbmuxd-2.1.1-2.fc45.x86_64
                Module libssl.so.4 from rpm openssl-4.0.3-1.fc45.x86_64
                Module libffi.so.8 from rpm libffi-3.5.2-3.fc45.x86_64
                Module libwayland-cursor.so.0 from rpm wayland-1.26.0-3.fc45.x86_64
                Module libicudata.so.78 from rpm icu-78.3-9.fc45.x86_64
                Module libgraphite2.so.3 from rpm graphite2-1.3.14-22.fc45.x86_64
                Module libXext.so.6 from rpm libXext-1.3.6-6.fc45.x86_64
                Module libpcre2-8.so.0 from rpm pcre2-10.49-1.fc45.x86_64
                Module libxml2.so.16 from rpm libxml2-2.15.4-1.fc45.x86_64
                Module libGLdispatch.so.0 from rpm libglvnd-1.7.0-10.fc45.x86_64
                Module liblzma.so.5 from rpm xz-5.8.3-2.fc45.x86_64
                Module libbz2.so.1 from rpm bzip2-1.0.8-24.fc45.x86_64
                Module libselinux.so.1 from rpm libselinux-3.11-5.fc45.x86_64
                Module libblkid.so.1 from rpm util-linux-2.42.4-1.fc45.x86_64
                Module libXau.so.6 from rpm libXau-1.0.12-5.fc45.x86_64
                Module libproxy.so.1 from rpm libproxy-0.5.12-3.fc45.x86_64
                Module libbrotlidec.so.1 from rpm brotli-1.2.1-1.fc45.x86_64
                Module libgssapi_krb5.so.2 from rpm krb5-1.22.3-1.fc45.x86_64
                Module libplist-2.0.so.4 from rpm libplist-2.7.0-4.fc45.x86_64
                Module libimobiledevice-1.0.so.6 from rpm libimobiledevice-1.4.0-7.fc45.x86_64
                Module libwayland-client.so.0 from rpm wayland-1.26.0-3.fc45.x86_64
                Module libQt6WaylandClient.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module ld-linux-x86-64.so.2 from rpm glibc-2.44-2.fc45.x86_64
                Module libzstd.so.1 from rpm zstd-1.6.0-1.fc45.x86_64
                Module libcrypto.so.4 from rpm openssl-4.0.3-1.fc45.x86_64
                Module libpcre2-16.so.0 from rpm pcre2-10.49-1.fc45.x86_64
                Module libb2.so.1 from rpm libb2-0.98.1-16.fc45.x86_64
                Module libdouble-conversion.so.3 from rpm double-conversion-3.4.0-4.fc45.x86_64
                Module libsystemd.so.0 from rpm systemd-262.2-1.fc45.x86_64
                Module libicuuc.so.78 from rpm icu-78.3-9.fc45.x86_64
                Module libicui18n.so.78 from rpm icu-78.3-9.fc45.x86_64
                Module libdbus-1.so.3 from rpm dbus-1.16.4-2.fc45.x86_64
                Module libz.so.1 from rpm zlib-ng-2.3.3-6.fc45.x86_64
                Module libfreetype.so.6 from rpm freetype-2.14.3-3.fc45.x86_64
                Module libharfbuzz.so.0 from rpm harfbuzz-15.0.0-2.fc45.x86_64
                Module libpng16.so.16 from rpm libpng-1.6.59-1.fc45.x86_64
                Module libOpenGL.so.0 from rpm libglvnd-1.7.0-10.fc45.x86_64
                Module libGLX.so.0 from rpm libglvnd-1.7.0-10.fc45.x86_64
                Module libxkbcommon.so.0 from rpm libxkbcommon-1.13.1-4.fc45.x86_64
                Module libglib-2.0.so.0 from rpm glib2-2.90.1-1.fc45.x86_64
                Module libfontconfig.so.1 from rpm fontconfig-2.18.4-1.fc45.x86_64
                Module libEGL.so.1 from rpm libglvnd-1.7.0-10.fc45.x86_64
                Module libKF6BreezeIcons.so.6 from rpm kf6-breeze-icons-6.32.0-1.fc45.x86_64
                Module libKF6Archive.so.6 from rpm kf6-karchive-6.32.0-1.fc45.x86_64
                Module libudev.so.1 from rpm systemd-262.2-1.fc45.x86_64
                Module libmount.so.1 from rpm util-linux-2.42.4-1.fc45.x86_64
                Module libm.so.6 from rpm glibc-2.44-2.fc45.x86_64
                Module libxcb-keysyms.so.1 from rpm xcb-util-keysyms-0.4.1-10.fc45.x86_64
                Module libXfixes.so.3 from rpm libXfixes-6.0.1-8.fc45.x86_64
                Module libxcb-res.so.0 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libxcb.so.1 from rpm libxcb-1.17.0-8.fc45.x86_64
                Module libX11.so.6 from rpm libX11-1.8.13-3.fc45.x86_64
                Module libQt6Network.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libQt6Concurrent.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libKF6Solid.so.6 from rpm kf6-solid-6.32.0-1.fc45.x86_64
                Module libKF6Service.so.6 from rpm kf6-kservice-6.32.0-1.fc45.x86_64
                Module libKF6Codecs.so.6 from rpm kf6-kcodecs-6.32.0-1.fc45.x86_64
                Module libKF6ColorScheme.so.6 from rpm kf6-kcolorscheme-6.32.0-1.fc45.x86_64
                Module libKF6GuiAddons.so.6 from rpm kf6-kguiaddons-6.32.0-1.fc45.x86_64
                Module libKF6IconWidgets.so.6 from rpm kf6-kiconthemes-6.32.0-1.fc45.x86_64
                Module libKF6ItemViews.so.6 from rpm kf6-kitemviews-6.32.0-1.fc45.x86_64
                Module libQt6PrintSupport.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libQt6Xml.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libKF6GlobalAccel.so.6 from rpm kf6-kglobalaccel-6.32.0-1.fc45.x86_64
                Module libc.so.6 from rpm glibc-2.44-2.fc45.x86_64
                Module libQt6Core.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libQt6DBus.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libQt6Gui.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libKF6ConfigCore.so.6 from rpm kf6-kconfig-6.32.0-1.fc45.x86_64
                Module libKF6ConfigGui.so.6 from rpm kf6-kconfig-6.32.0-1.fc45.x86_64
                Module libQt6Widgets.so.6 from rpm qt6-qtbase-6.11.2-4.fc45.x86_64
                Module libKF6WidgetsAddons.so.6 from rpm kf6-kwidgetsaddons-6.32.0-1.fc45.x86_64
                Module libKF6I18n.so.6 from rpm kf6-ki18n-6.32.0-1.fc45.x86_64
                Module libKF6IconThemes.so.6 from rpm kf6-kiconthemes-6.32.0-1.fc45.x86_64
                Module libKF6CoreAddons.so.6 from rpm kf6-kcoreaddons-6.32.0-1.fc45.x86_64
                Module libKF6Crash.so.6 from rpm kf6-kcrash-6.32.0-1.fc45.x86_64
                Module libKF6KIOCore.so.6 from rpm kf6-kio-6.32.0-1.fc45.x86_64
                Module libKF6WindowSystem.so.6 from rpm kf6-kwindowsystem-6.32.0-1.fc45.x86_64
                Module libKF6KIOGui.so.6 from rpm kf6-kio-6.32.0-1.fc45.x86_64
                Module libKF6ConfigWidgets.so.6 from rpm kf6-kconfigwidgets-6.32.0-1.fc45.x86_64
                Module libKF6XmlGui.so.6 from rpm kf6-kxmlgui-6.32.0-1.fc45.x86_64
                Module libKF6Parts.so.6 from rpm kf6-kparts-6.32.0-1.fc45.x86_64
                Module okular from rpm okular-26.08.3-1.fc45.x86_64
                Stack trace of thread 5111:
                #0  0x00007f382c8f1cec __pthread_kill_implementation (libc.so.6 + 0xefcec)
                #1  0x00007f382c895f4e raise (libc.so.6 + 0x93f4e)
                #2  0x00007f382c87d43f abort (libc.so.6 + 0x7b43f)
                #3  0x00007f382d0944ee _Z6qAbortv (libQt6Core.so.6 + 0x2944ee)
                #4  0x00007f382d0f06b1 _ZL10qt_message9QtMsgTypeRK18QMessageLogContextPKcP13__va_list_tag (libQt6Core.so.6 + 0x2f06b1)
                #5  0x00007f382d095c95 _ZNK14QMessageLogger5fatalEPKcz (libQt6Core.so.6 + 0x295c95)
                #6  0x00007f382d88a6c9 _ZL13init_platformRK7QStringS1_S1_RiPPc.cold (libQt6Gui.so.6 + 0x28a6c9)
                #7  0x00007f382d95224d _ZN22QGuiApplicationPrivate25createPlatformIntegrationEv (libQt6Gui.so.6 + 0x35224d)
                #8  0x00007f382d952eb8 _ZN22QGuiApplicationPrivate21createEventDispatcherEv (libQt6Gui.so.6 + 0x352eb8)
                #9  0x00007f382d18ce35 _ZN23QCoreApplicationPrivate4initEv (libQt6Core.so.6 + 0x38ce35)
                #10 0x00007f382d9570c6 _ZN22QGuiApplicationPrivate4initEv (libQt6Gui.so.6 + 0x3570c6)
                #11 0x00007f382e4f6b15 _ZN19QApplicationPrivate4initEv (libQt6Widgets.so.6 + 0x2f6b15)
                #12 0x000055b5f75dacda main (okular + 0x1bcda)
                #13 0x00007f382c87f301 __libc_start_call_main (libc.so.6 + 0x7d301)
                #14 0x00007f382c87f418 __libc_start_main@@GLIBC_2.34 (libc.so.6 + 0x7d418)
                #15 0x000055b5f75dd2b5 _start (okular + 0x1e2b5)
                ELF object binary architecture: AMD x86-64
```