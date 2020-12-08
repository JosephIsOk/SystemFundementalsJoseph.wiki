<pre>
:TKT
set /p TKTNUM=What is the ticket number for this report? (e.g. 0001):
ECHO You entered: "%TKTNUM%"
set /p CHKTKT=Is this correct? (y/n)
If /i "%CHKTKT%"=="n" goto :TKT
cls


:USR
set /p USRNAME=Enter the userID authenticated at the time of the incident (e.g. bmookie):
ECHO You entered: "%USRNAME%"
set /p USR=Is this correct? (y/n)
If /i "%USR%"=="n" goto :USR
cls

 
REM Create location to save results
mkdir %TKTNUM%-%COMPUTERNAME%-Results
set resultsDir=%TKTNUM%-%COMPUTERNAME%-Results

REM Run commands to collect system information.
echo "Collecting Running Processes"
tasklist /svc /FO CSV > "%resultsDir%\tasklist.csv"

echo "Collecting network statistics"
netstat -an > "%resultsDir%\netstat.txt"

cd C:\Users\joemi\OneDrive\Desktop\Lab 9

BrowsingHistoryView.exe /stab > %resultsDir%\BrowsingHistory.txt 

cports.exe /stab > %resultsDir%\CPORTS.txt 

OpenedFilesView.exe /stab > %resultsDir%\OpenedFilesView.txt

USBDeview.exe /stab > %resultsDir%\USBDeview.txt

pslist.exe /stab > %resultsDir%\pslist.txt

PsInfo.exe /stab > %resultsDir%\PsInfo64.txt

REM Collect | from winprefetch from NirSoft
echo Collecting WinPrefetch
WinPrefetchView.exe /scomma "%resultsDir%\winprefetch.csv"
</pre>