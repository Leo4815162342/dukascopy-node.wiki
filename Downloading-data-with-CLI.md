`dukascopy-node` functionality can be executed both as a node script and as a CLI command.

Prior to version `1.13.0` CLI functionality was distributed as a separate package, but since that version it's now built-in into the `dukascopy-node` package see https://github.com/Leo4815162342/dukascopy-node/discussions/62

After you install `dukascopy-node`, you can use it via CLI in the following way:

```bash
npx dukascopy-cli -i btcusd -from 2019-01-01 -to 2019-01-14 -t m1 -f json
```

![dukascopy-node-cli](https://user-images.githubusercontent.com/12486774/165928641-ae7ea6f7-c5a9-4ab6-b153-c6bef5076433.gif)

The data file will be saved into the directory specified by `-dir` (`--directory`) parameter (which is `'./download'` folder be default).

In case of issues, see [Debugging](https://github.com/Leo4815162342/dukascopy-node/wiki/Debugging) section of the Wiki.




