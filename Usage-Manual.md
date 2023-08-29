Detailed usage manuals are under construction.

Here, the way to compile and run sample programs in `sample/` is provided.

1. Move to `sample/` directory using `cd` command
2. Copy sqlca.cbl in `../copy/` to the current directory.
3. Precomple sample programs.

```sh
ocesql INSERTTBL.cbl INSERTTBL.cob
ocesql FETCHTBL.cob FETCHTBL.cob
```

4. Compile generated COBOL programs with opensource COBOL 4J.

```sh
cobj INSRTTBL.cob FETCHTBL.cob
```

5. Execute programs
```sh
java INSERTTBL
java FETCHTBL
```