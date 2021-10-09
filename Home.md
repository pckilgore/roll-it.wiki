Welcome to the roll-it wiki!  Please feel free to edit and add examples!

# Scheduling Examples

## Mac

1. Copy the right binary for your architecture to a known directory, or to your
   PATH if you want to call it without a directory.
2. Run the commands below to add to you crontab:

```console
$ crontab -e # Edit to add...
$ crontab -l # Show what was added
50 12 * * 1-5 ~/bin/rollit
```

Explore other [options for cron values here](https://crontab.guru/)