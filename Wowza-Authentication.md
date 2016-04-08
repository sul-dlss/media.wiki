So given that the Server Side API is 2000 pages, has no table of contents (though it does have an index), I instead went to the forums.

### Server Side API unofficial javadoc so you can navigate it and get an overview:
https://streamtoolbox.com/api/index.html


### HTTP Provider for authentication in Wowza

from:  https://www.wowza.com/forums/content.php?762-How-to-use-server-side-modules-and-HTTP-Providers  contains:

"HTTP Providers are mini HTTP servers that can be used to extend Wowza Streaming Engine software functionality. They are configured on a per-port basis in [install-dir]/conf/VHost.xml. An individual HTTP Provider can be protected by a user name and password. Multiple HTTP Providers can be attached to one port and a specific HTTP Provider can be selected based on a request filter. An example HTTP Provider configuration looks like this:

```xml
<HTTPProvider>
    <BaseClass>com.wowza.wms.http.HTTPServerInfoXML</BaseClass>
    <RequestFilters>serverinfo*</RequestFilters>
    <AuthenticationMethod>admin-digest</AuthenticationMethod>
</HTTPProvider>
```
The BaseClass property is the fully qualified path of the class that overrides the HTTPProvider2Base class and implements the IHTTPProvider interface. The RequestFilters property is a pipe-separated (|) list of filters that control when this provider is invoked based on the HTTP request path. For example, the request filter in the previous example is only invoked if the path part of the HTTP request URL starts with serverinfo (for example, http://[wowza-ip-address]:8086/serverinfo). AuthenticationMethod is the authentication method that's used to control access to this HTTP Provider. Valid values are admin-digest and none. The admin-digest authentication method uses digest authentication (a challenge/response system to authenticate users--credentials are never sent in clear text) to controll access to the HTTP Provider. User names and passwords for admin-digest authentication are stored in the file [install-dir]/conf/admin.password. The none method allows all access."
