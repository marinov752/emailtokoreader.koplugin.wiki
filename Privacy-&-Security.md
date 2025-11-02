# Privacy & Security

* Passwords are stored **locally** on the device.  
* No data is sent to third-party servers.  
* No tracking or analytics.  
* Full source code is open and auditable.

### Configuration File

```lua
return {
    email = "your.email@gmail.com",
    password = "your-app-password",
    imap_server = "imap.gmail.com",
    imap_port = 993,
    use_ssl = true,
    download_path = "/mnt/us/Books/",
    debug_mode = false,
}
