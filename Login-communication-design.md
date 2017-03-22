**the format of json example : **
{"name":"aaa",
  "username":"bbb",
"password":"6565"
}
http://localhost:8080/login ( username and password is needed)
http://localhost:8080/register ( all values are needed)
http://localhost:8080/delete  ( username and password is needed)

* output: 
login >> String >> "found" or "UserNotFound" or "failedHashingCode" or "failedConnectionToDb"
register >> String >> "alreadyRegistered" or "done" or "failedHashingCode" or "failedConnectionToDb"
delete >> String >> "UserNotFound" or "done" or "failedHashingCode" or "failedConnectionToDb"