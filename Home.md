Welcome to the roll-it wiki!  Please feel free to edit and add examples!

# Scheduling Examples

## Mac

1. Copy the right binary for your architecture to a directory in your PATH
2. Run the commands below to add to you crontab:

```console
$ crontab -e # Edit to add...
$ crontab -l # Show what was added
50 12 * * 1-5 ~/bin/rollit
```

Explore other [options for cron values here](https://crontab.guru/)