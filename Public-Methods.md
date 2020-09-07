`LogfileWriter();`
The constructor of the class. It do not use an argument.

`~LogfileWriter();`
The destructor of the class. It do not use an argument.

`void Test();`
This method is only for tests. It returns the `protected: std::string testString`.

`bool SetLogfilePath(std::string path);`
This method is important! Here you set the Path to the logfile as argument. For Linux it is for example `~/home/user/log`. For Windows it is for example `D:\\user\\log`.

`bool SetLogfileName(std::string name);`
This method is important! Here you set the name of the logfile as argument. For Linux it is for example `"myLogfile.txt"`. For Windows it is for example `"My Logfile.txt"`.

`std::string GetLogfilePath();`
This method returns the path of the logfile.

`std::string GetLogfileName();`
This method returns the name of the logfile.

`bool DoLog(std::string logtext); | bool DoLog(std::string logtext, LogLevel logLevel);`
With this method you can write text to your logfile. This method do not use a loglevel argument. if you want an loglevel, you can use `bool DoLog(std::string logtext, LogLevel logLevel);`. 

`std::string BoolToString(bool b);``
With that method you can get a true or false as a string.