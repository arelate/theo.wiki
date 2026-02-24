## tl;dr;

- Run `theo connect -url {VangoghAddress} -username {Username} -password {Password}`

## Connecting to vangogh

Prior to running other operations, `theo` needs to be set up to connect to `vangogh`:

`theo connect -url <vangogh address> -username <username> -password <password>` - you need to provide url (e.g. https://vangogh.example.com), username and password for a user authorized to access API and download files from that `vangogh` instance (this is set in `vangogh` configuration). Other parameters are optional.

This is only needed to be done once and `theo` will authorize, store session token and validate it as needed.  This should work until `vangogh` session is valid. Then you'd run `theo connect` again.

If you ever need to reset this configuration, `connect -reset` can help with that.