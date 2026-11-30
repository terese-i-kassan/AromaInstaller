@echo off
setlocal EnableExtensions

REM ============================================================
REM  App download URLs - edit these if a download ever changes
REM ============================================================
set "URL_APPSTORE=https://github.com/fortheusers/hb-appstore/releases/download/v2.3.2/appstore.wuhb"
set "URL_WUDD=https://wiiu.cdn.fortheusers.org/zips/wudd.zip"
set "URL_WUPINSTALLER=https://wiiu.cdn.fortheusers.org/zips/wup_installer_gx2_wuhb.zip"
set "URL_COMPAT=https://wiiu.cdn.fortheusers.org/zips/CompatTitleInstaller.zip"
set "URL_SAVEMII=https://wiiu.cdn.fortheusers.org/zips/SaveMiiProcessMod.zip"
set "URL_UTHEME=https://wiiu.cdn.fortheusers.org/zips/UTheme.zip"

:Driveselect
cls
echo Enter the drive letter of your SD card (example: E)
set /p drive=Letter: 
set "drive=%drive:~0,1%"
if not exist "%drive%:\" (
    echo Drive %drive%: was not found, press any key to try again...
    pause >nul
    goto :Driveselect
)
cd /d %drive%:\

:Aroma
cls
echo Downloading Aroma files...
call :Download "https://aroma.foryour.cafe/api/download?packages=environmentloader,wiiu-nanddumper-payload" "payload.zip" || goto :AromaFail
call :Download "https://aroma.foryour.cafe/api/download/base" "base.zip" || goto :AromaFail
call :Extract "base.zip" || goto :AromaFail
call :Extract "payload.zip" || goto :AromaFail
del payload.zip >nul 2>&1
del base.zip >nul 2>&1
if not exist "wiiu\environments\aroma\modules\setup" mkdir "wiiu\environments\aroma\modules\setup"
call :Download "https://github.com/marco-calautti/SigpatchesModuleWiiU/releases/download/1.2/01_sigpatches.rpx" "wiiu\environments\aroma\modules\setup\01_sigpatches.rpx" || echo Sigpatches module failed to download.
echo.
echo Aroma step finished. Press any key to continue...
pause >nul
goto :MainMenu

:AromaFail
del payload.zip >nul 2>&1
del base.zip >nul 2>&1
echo.
echo Aroma couldn't install. See the error above.
echo Press any key to exit...
pause >nul
exit /b

REM ============================================================
:MainMenu
cls
echo ====================================
echo              Main Menu 
echo ====================================
echo [1] Plugins
echo [2] Apps
echo [3] Exit
echo ====================================
set "opt="
set /p opt=Option: 
if "%opt%"=="1" goto :Plugins
if "%opt%"=="2" goto :Apps
if "%opt%"=="3" goto :Quit
goto :MainMenu

:Quit
cls
echo Done. You can now safely eject your SD card.
echo.
pause
exit

REM ============================================================
:Plugins
cls
echo ====================================
echo              Plugins
echo ====================================
echo [1] Bloopair
echo [2] Inkay(Pretendo)
echo [3] FTPiiU
echo [4] SDCafiine
echo [5] Screenshot Plugin
echo [6] SwipSwapMe
echo [7] Back
echo ====================================
set "opt="
set /p opt=Option: 
if "%opt%"=="1" call :GetZip "https://aroma.foryour.cafe/api/download?packages=bloopair" "Bloopair"
if "%opt%"=="2" call :GetZip "https://aroma.foryour.cafe/api/download?packages=inkay" "Inkay (Pretendo)"
if "%opt%"=="3" call :GetZip "https://aroma.foryour.cafe/api/download?packages=ftpiiu" "FTPiiU"
if "%opt%"=="4" call :GetZip "https://aroma.foryour.cafe/api/download?packages=sdcafiine" "SDCafiine"
if "%opt%"=="5" call :GetZip "https://aroma.foryour.cafe/api/download?packages=screenshotplugin" "Screenshot Plugin"
if "%opt%"=="6" call :GetZip "https://aroma.foryour.cafe/api/download?packages=swipswapme" "SwipSwapMe"
if "%opt%"=="7" goto :MainMenu
goto :Plugins

REM ============================================================
:Apps
cls
echo ====================================
echo               Apps
echo ====================================
echo [1] Homebrew Apps Store
echo [2] Wudd (Game Dumping)
echo [3] WUP Installer GX2
echo [4] Compact Installer (vWii Homebrew)
echo [5] SaveMII (Save Manager)
echo [6] UTheme (Theme Manager/Installer)
echo [7] Back
echo ====================================
set "opt="
set /p opt=Option: 
if "%opt%"=="1" call :GetWuhb "%URL_APPSTORE%" "Homebrew Apps Store" "appstore.wuhb"
if "%opt%"=="2" call :GetZip "%URL_WUDD%" "Wudd"
if "%opt%"=="3" call :GetZip "%URL_WUPINSTALLER%" "WUP Installer GX2"
if "%opt%"=="4" call :GetZip "%URL_COMPAT%" "Compact Installer"
if "%opt%"=="5" call :GetZip "%URL_SAVEMII%" "SaveMII"
if "%opt%"=="6" call :GetZip "%URL_UTHEME%" "UTheme"
if "%opt%"=="7" goto :MainMenu
goto :Apps

REM ============================================================
REM  Helpers (everything below this line is only reached via CALL)
REM ============================================================

REM Download "url" "outfile" - shows the real error and HTTP status on failure
:Download
set "http=000"
for /f %%c in ('curl -L -sS -o "%~2" -w "%%{http_code}" "%~1"') do set "http=%%c"
if "%http%"=="200" exit /b 0
echo.
echo Download failed. HTTP status: %http%
echo URL: %~1
del "%~2" >nul 2>&1
exit /b 1

REM Extract "zipfile" - extracts on the PC first, then copies to the SD card.
REM Extracting straight onto the SD card fails on some cards.
:Extract
set "TMPX=%TEMP%\aroma_extract"
if exist "%TMPX%" rmdir /s /q "%TMPX%"
mkdir "%TMPX%"
tar -xmf "%~1" -C "%TMPX%"
if errorlevel 1 goto :ExtractFail
xcopy "%TMPX%\*" %drive%:\ /E /Y /I /Q >nul
if errorlevel 1 goto :CopyFail
rmdir /s /q "%TMPX%" >nul 2>&1
exit /b 0

:ExtractFail
echo.
echo Extraction of %~1 failed.
rmdir /s /q "%TMPX%" >nul 2>&1
exit /b 1

:CopyFail
echo.
echo Copying %~1 to %drive%: failed. Is the SD card full or write-protected?
rmdir /s /q "%TMPX%" >nul 2>&1
exit /b 1

REM GetZip "url" "name" - download a zip and install it to the SD card
:GetZip
cls
echo Downloading %~2...
call :Download "%~1" "dl_temp.zip" || goto :DlFail
call :Extract "dl_temp.zip" || goto :DlFail
del "dl_temp.zip" >nul 2>&1
echo.
echo %~2 installed successfully, press any key to return...
pause >nul
exit /b 0

REM GetWuhb "url" "name" "file" - download a single .wuhb into wiiu\apps
:GetWuhb
cls
echo Downloading %~2...
if not exist "wiiu\apps" mkdir "wiiu\apps"
call :Download "%~1" "wiiu\apps\%~3" || goto :DlFail
echo.
echo %~2 installed successfully, press any key to return...
pause >nul
exit /b 0

:DlFail
del "dl_temp.zip" >nul 2>&1
echo.
echo %~2 couldn't install. See the error above.
echo Press any key to return...
pause >nul
exit /b 1
