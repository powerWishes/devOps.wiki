1. Write a bat file for each project to build, start, stop, restart, etc.
    here is the file.
```
@echo off
 
::默认PID，无需修改
set "PID=999999"
::记录当前目录，无需修改
set "CURRENT_PATH=%cd%"
 
::指定java_home路径，不能起名JAVA_HOME，会覆盖环境变量
set "JAVA_HOME_CUSTOM=C:\Program Files\Java\jdk1.8.0_211"
::指定jre_home
set "JRE_HOME_CUSTOM=%JAVA_HOME_CUSTOM%\jre"
::指定maven_home，不能起名MAVEN_HOME，会覆盖环境变量
set "MAVEN_HOME_CUSTOM=C:\Users\caosong\application\apache-maven-3.6.1"
 
 
::指定程序工作路径
set "SERVICE_DIR=C:\Users\caosong\xiaowei\chanpay-base\chanpay-service-base"
::指定程序包名
set "JARNAME=chanpay-service-base.jar"
::指定程序端口号
set "port=7281"
::指定程序启动日志名
set "LOG_FILE=chanpay-service-base.log"
 
 
 
::流程控制
if "%1"=="build" (
  call:BUILD
) else (
  if "%1"=="start" (
    call:START
  ) else (
    if "%1"=="stop" ( 
      call:STOP 
    ) else ( 
      if "%1"=="restart" (
	    call:RESTART 
	  ) else ( 
	    call:DEFAULT 
	  )
    )
  )
)
goto:eof
 

::构建jar包
:BUILD
echo %JARNAME% is building
cd /d %SERVICE_DIR%
call %MAVEN_HOME_CUSTOM%\bin\mvn clean install
echo == service build success == 
goto:eof
 
::启动jar包
:START
cd /d %SERVICE_DIR%
echo %JARNAME% is running
start /b "%JRE_HOME_CUSTOM%\bin\" java.exe -Xms128m -Xmx512m -jar %SERVICE_DIR%\target\%JARNAME% > %CURRENT_PATH%\logs\%LOG_FILE%
cd /d %CURRENT_PATH%
echo == service start success == 
goto:eof
 
 
::停止java程序运行
:STOP
echo %JARNAME% is stoping
call:findPid
call:shutdown
echo == service stop success == 
goto:eof
 
 
::重启jar包
:RESTART
echo %JARNAME% is restarting
call:STOP
call:sleep2
call:START
echo == service restart success == 
goto:eof
 
 
::执行默认方法--重启jar包
:DEFAULT
echo Now choose default item : restart
call:STOP
call:sleep2
call:START
echo == service restart success == 
goto:eof
 
 
::找到端口对应程序的pid
:findPid
echo finding pid
for /f "tokens=5" %%i in ('netstat -aon ^| findstr %port%') do (
    set "PID=%%i"
)
if "%PID%"=="999999" ( echo pid not find, skip stop . ) else ( echo pid is %PID%. )
goto:eof
 
 
::杀死pid对应的程序
:shutdown
if not "%PID%"=="999999" ( taskkill /f /pid %PID% )
goto:eof
 
 
::延时5秒
:sleep5
ping 127.0.0.1 -n 5 >nul
goto:eof
 
 
::延时2秒
:sleep2
ping 127.0.0.1 -n 2 >nul
goto:eof
```
2. Write a bat file to control others, so you can realize flexible management.
   Here is an example.
```
@echo off
 
::默认PID，无需修改
set "PID=999999"
::记录当前目录，无需修改
set "CURRENT_PATH=%cd%"
 
::定义脚本目录
set "BAT_COMAND_PATH=%cd%"
 
 
 
::流程控制
if "%1"=="build" (
  call:BUILD
) else (
  if "%1"=="start" (
    call:START
  ) else (
    if "%1"=="stop" ( 
      call:STOP 
    ) else ( 
      if "%1"=="restart" (
	    call:RESTART 
	  ) else ( 
	    call:DEFAULT 
	  )
    )
  )
)
goto:eof
 

::构建jar包
:BUILD
start /b %BAT_COMAND_PATH%\facade build
call:sleep30
start /b %BAT_COMAND_PATH%\service-base build
goto:eof
 
::启动jar包
:START
start /b %BAT_COMAND_PATH%\service-base start
echo == service start success == 
goto:eof
 
 
::停止java程序运行
:STOP
echo stoping
start /b %BAT_COMAND_PATH%\service-base stop
echo == service stop success == 
goto:eof
 
 
::重启jar包
:RESTART
echo restarting
start /b %BAT_COMAND_PATH%\service-base restart
echo == service restart success == 
goto:eof
 
 
::执行默认方法--重启jar包
:DEFAULT
echo Now choose default item : restart
start /b %BAT_COMAND_PATH%\service-base
echo == service restart success == 
goto:eof

 
::延时30秒
:sleep30
ping 127.0.0.1 -n 30 >nul
goto:eof

::延时5秒
:sleep5
ping 127.0.0.1 -n 5 >nul
goto:eof
 
::延时2秒
:sleep2
ping 127.0.0.1 -n 2 >nul
goto:eof
```