# Welcome to the SuperOffice.WebApi-Samples wiki!

Main information is in the [README.md](https://github.com/SuperOffice/SuperOffice.WebApi-Samples) in the root of this repo.

## Change log:

## TBD release...

### Updates for SuperOffice.WebApi-Samples 1.0.0-preview1
* Fixed [Issue #1](https://github.com/SuperOffice/SuperOffice.WebApi-Samples/issues/1), NullReferenceException when using AuthorizationUserNamePassword 
* Added IAddHeader interface to allow IAuthorization implementations opportunity to optionally add headers 
  * i.e. for AuthorizationSystemUserToken & So-AppToken
* Removed optional token validation on AuthorizationAccessToken. Token validation is mandatory.
* Added SuperOffice.WebApi.Utilities.UrlUtility for common URL's based on Online Environment.
* Added SuperOffice.WebApi.AuthorizationUserToken. This is on-site option, more info in the README.

## 2 Nov 2020

Initial release on Nuget of SuperOffice.WebApi-Samples 1.0.0-preview