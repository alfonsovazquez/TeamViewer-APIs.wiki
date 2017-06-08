Welcome to the TeamViewer-APIs wiki!

As mentioned in the readme file you can combine multiple API calls to achieve the different tasks. Many of the Teamviewer API calls have parameters to help filter and accurately use information. Here I will add just the URL functionality, but each of the python api calls will the parameters as comments. 

Via the URL https://start.teamviewer.com and additional parameters, it is possible to request connections
or call up TeamViewer features. Because the features are called up via a browser, you can use this method
from any application or operating system. In conjunction with the TeamViewer web API, this will offer easy integration of TeamViewer features into your own application environment.

URLs for connections with devices

URL Request
start.teamviewer.com/<remotecontrol_id> Remote control (using password)
start.teamviewer.com/device/<remotecontrol_id>/authorization/password/mode/filetransfer

File transfer (using password)
Appendix A
TeamViewer API - Documentation www.teamviewer.com Page 67 of 67
URL Request
start.teamviewer.com/device/<remotecontrol_id>/authorization/password/mode/control

Remote control (using password)
start.teamviewer.com/device/<remotecontrol_id>/authorization/password/mode/vpn

VPN (using password)
start.teamviewer.com/device/<remotecontrol_id>/mode/chat Chat

URLs for connections with contacts
URL Request
start.teamviewer.com/contact/<contact_id>/authorization/password/mode/control

Remote control (using password)
start.teamviewer.com/contact/<contact_id>/authorization/password/mode/filetransfer

File transfer (using password)
start.teamviewer.com/contact/<contact_id>/authorization/password/mode/vpn

VPN (using password)
start.teamviewer.com/contact/<contact_id>/authorization/prompt/mode/present

Presentation (prompt for confirmation)
start.teamviewer.com/contact/<contact_id>/authorization/prompt/mode/control

Remote control (prompt for
confirmation)
start.teamviewer.com/contact/<contact_id>/authorization/prompt/mode/videocall

Video Call (prompt for confirmation)
start.teamviewer.com/contact/<contact_id>/authorization/prompt/mode/sendfile

Send file (prompt for confirmation)
start.teamviewer.com/contact/<contact_id>/mode/chat Chat

HTTP response codes
200 – OK: Used for successful GET, POST and DELETE.
204 – No Content: Used for PUT to indicate that the update succeeded, but no content is included in the
response.
400 – Bad Request: One or more parameters for this function is either missing, invalid or unknown. Details
should be included in the returned JSON.
401 – Unauthorized: Access token not valid (expired, revoked, …) or not included in the header.
403 – Forbidden / Rate Limit Reached: IP blocked or rate limit reached.
500 – Internal Server Error: Some (unexpected) error on the server. The same request should work if the
server works as intended.

 
