# Signing in

turbomost needs the HTTPS address of a server and a session on it. There are
four ways to get one:

```sh
turbomost --login-token     # a token copied from the browser
turbomost --login-password  # a user name and a password
turbomost --login           # single sign-on through GitLab in the browser
turbomost --login-oauth     # OAuth, with a client registered on the server
```

## A token from the browser

This works with any way the server signs you in, Google and SAML included:

1. Sign in to the server in your browser as usual.
2. Open the developer tools (F12), then Application > Cookies (Storage in
   Firefox), and pick the address of the server.
3. Copy the value of the cookie `MMAUTHTOKEN`. Do not send it to anyone: it is
   as good as your password.
4. Run `turbomost --login-token`, enter the address of the server and paste the
   token.

## A password

`turbomost --login-password` asks for the address, the user name or email,
the password and, if the server asks for it, the code of two-factor
authentication. It works only where the server allows signing in by
password.

## Single sign-on and OAuth

`turbomost --login` prints a link to sign in through GitLab. The browser hands
the result back to turbomost; if it does not, paste the address of the last
page into the terminal. `turbomost --login-oauth` needs `oauth_client_id` in
the [settings](Settings-and-files).

## More servers

File > Sign in to a server adds a server while the program runs, with a token
or a password. Each server gets a branch of its own in the channel tree. Signing
in to a server that is already there replaces its token.

File > Remove server removes a server and its token from this computer. The
session on the server stays: sign out in the browser to end it.

## When the session ends

The status at the top right says **Session expired**. Sign in again with File >
Sign in to a server: the drafts of that server are lost, the rest stays.

The tokens are kept in `~/.config/turbomost/`, in files only you can read.
turbomost refuses a token file that others can read.
