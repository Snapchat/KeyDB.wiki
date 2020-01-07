KeyDB Pro is an enhanced version of KeyDB offered under a commercial license.  KeyDB Pro supports the development of open source KeyDB and provides a number of features not available in open source such as:

  - High Performance FLASH
  - MVCC and background tasks
  - Forkless background save

## Launching KeyDB Pro

KeyDB Pro is distributed alongside open source KeyDB in the same docker image.  Launching KeyDB with --enable-pro on the command line or in your configuration file will cause KeyDB to execute the pro binary in place of the open source version.  

E.g. to launch KeyDB Pro with flash you would use:

`./keydb-server --enable-pro --storage-provider flash /path/to/flash/db`

You may also invoke the Pro binary directly:

`./keydb-pro-server --storage-provider flash /path/to/flash/db`

## Commitment To Open Source

KeyDB Pro is intended to finance and support the development of KeyDB which will always remain open source under the BSD license.  All pro features will always be kept in a separate binary to differentiate it from our open source distribution.