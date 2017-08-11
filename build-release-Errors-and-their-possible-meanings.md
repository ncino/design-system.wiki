This page is dedicated to the error messages that can be received during the "build-release" process designed by ncino.

Broken Pipe!

> Exception: 
> An error has occurred.
> Error Code: 2
> Error Message: 
> release-helper: ConnectionError(ProtocolError('Connection aborted.', error(32, 'Broken pipe')),)

If during a CI deployment, (or even a local deployment) you get this error is seems very cryptic. It means you, or the program on your behalf has tried to do something Github deems "not allowable" and it breaks the connection with the client instantly.  

The TYPICAL answer to this is updating the VERSION number in the '/release.json' file. There are other things that can cause this, such as invalid permissions, or a bad connection.  But most of the time when this happens you have tried to create a "RELEASE" in github that already exists, and by incrementing the version number you are creating a new release that hopefully doesn't already exist.

