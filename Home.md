Catacomb can be configured to avoid camera cutouts and rounded corners using the
`catacomb msg deadzone` command. The following list provides example values to
get started with specific devices. These commands should be placed in your
`initrc` configuration file.

To contribute configurations for new devices, please open an issue.

### Fairphone 5

```sh
catacomb msg deadzone global --orientation portrait --bottom 90
catacomb msg deadzone global --orientation inverse-portrait --top 120
catacomb msg deadzone global --orientation landscape --top 105 --bottom 105 --left 10 --right 10
catacomb msg deadzone global --orientation inverse-landscape --top 105 --bottom 105 --left 10 --right 10
catacomb msg deadzone fullscreen --top 105 --bottom 105 --left 10 --right 10
```