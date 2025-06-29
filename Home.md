Welcome to the birdnet-scout wiki!

# Using `tmux` to keep process going

If you SSH into the scout hardware, start the server, and then leave, the server will stop when the ssh session times out. You can use tmux to keep a session going in the background.

## Start a session

```
tmux
```

## Detach from session

ctrl+B then D

https://www.howtogeek.com/671422/how-to-use-tmux-on-linux-and-why-its-better-than-screen/