# omp-plugins

[oh-my-pi (omp)](https://github.com/can1357/oh-my-pi) plugin marketplace `ryok90-omp`.

## Use

```
/marketplace add ryok90/omp-plugins
/marketplace install omp-pr-tracker@ryok90-omp
```

Or from the shell: `omp plugin marketplace add ryok90/omp-plugins` then `omp plugin install omp-pr-tracker@ryok90-omp`. Restart omp after installing.

## Plugins

| Plugin | Description |
| --- | --- |
| [omp-pr-tracker](https://github.com/ryok90/omp-pr-tracker) | Lists the GitHub PRs opened or pushed to during the current session, above the prompt |

## Adding a release

Bump the plugin's `version` in `.omp-plugin/marketplace.json`; `omp plugin upgrade` only offers upgrades for entries whose `version` changed.

## License

MIT
