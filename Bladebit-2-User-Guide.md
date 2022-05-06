# Bladebit 2 User Guide


## CLI usage
Bladebit CLI's syntax has changed to a command based format to accomodate for the different plotting methods now included, and to allow for some helper tools to be included as well. If you are familiar with CLI tools such as `git`, `docker`, `lldb`, etc. then this should feel right at home.

The new format is as follows:
`bladebit [GLOBAL_OPTIONS] <command> [COMMAND_OPTIONS]`

Where `GLOBAL_OPTIONS` are options that may apply to multiple commands, or to the whole application state. `COMMAND_OPTIONS` are options which are specific to the specified `command` and they must be to typed immediately following the `command`. 

To learn more about a specific command, type `bladebit help <command>` or `bladebit -h <command>`.


## Plotting to disk

Use the `diskplot` command to use the new disk plotting feature. Type `bladebit help diskplot` or `bladebit diskplot -h` to learn more about the `diskplot` command and all its options.

### Example usage

To begin using the `diskplot` command, you will need your farmer public key, and one of your pool public key *(for OG plots)* or a pool contract address (*for pool plots)*.

You can obtain those values by doing the following with the official chia CLI:

```bash
# To get farmer public key and pool public key
chia keys show

# To get your pool contract address
chia plotnft show
```

You will also need at least a 500GB drive of temporary storage for plotting.

As an example, you can start plotting with the minimum configuration required like so:

```bash
./bladebit -f <farmer_pub_key> -c <pool_contract_address> diskplot -t1 <temporary_dir> <output_dir>
```

Where you would replace `<farmer_pub_key>` and `<pool_contract_address>` with your farmer public key and your pool contract address, respectively, `<temporary_dir>` and `<output_dir>` with paths to a temporary work directory and a final output directory, respectively.

With this command, bladebit will immediately begin creating a plot. However, the default config is far from ideal as it will default to using the maximum available CPU threads for all phases.