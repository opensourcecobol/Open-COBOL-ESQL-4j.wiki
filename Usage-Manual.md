Detailed usage manuals are under construction.

Here, the way to compile and run sample programs in `sample/` is provided.

1. Move to `sample/` directory using `cd` command
2. Copy sqlca.cbl in `../copy/` to the current directory.
3. Precomple sample programs.

```sh
ocesql INSERTTBL.cbl INSERTTBL.cob
ocesql FETCHTBL.cob FETCHTBL.cob
```