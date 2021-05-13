### Lib Description 
The logging library is a CSDL library used for logging messages, warnings and errors.
### Create Log
You create a log using `public Log(int logState, string path = "")` if logState is 1 the log will write to file using the file path and if logState is two it will write to console.
### Functions 

LOG STUFF:
`public void LogMsg(string Msg, int Line, string FileName, int MessageStatus = 0)` Msg is the message you want to log line is the line the error or warning is from same with the FileName if you are just logging a message just put 0 and "", if MessageStatus is 0 it will be a message, if its 1 it be a warning and if its 2 it will be an error.