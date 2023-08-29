# Requirements

* Open-source database.
  OCESQL 4J currently supports PostgreSQL database only.

* [opensource COBOL 4j](https://github.com/opensourcecobol/opensourcecobol4j) v1.0.14 or later.

* [sbt](https://www.scala-sbt.org/).


# Installation

## Install opensource COBOL 4J

See [Installation guides of opensource COBOL 4J](https://github.com/opensourcecobol/opensourcecobol4j/wiki).

## Install required JAR files:

### PostgreSQL JDBC driver

Download [the PostgreSQL JDBC driver](https://jdbc.postgresql.org/download.html) and add the path to $CLASSPATH.
Copy the PostgreSQL JDBC jar file to `dblib/lib/postgresql.jar`

### libcobj.jar

Copy libcobj.jar, which is the runtime library of opensource COBOL 4J, to `dblibj/lib/libcobj.jar`.
After you complete the installation procedure described in [Installation guides of opensource COBOL 4J](https://github.com/opensourcecobol/opensourcecobol4j/wiki), you can find libcobj.jar in `/usr/lib/opensourcecobol4j/`.

### sbt

See [the official Installation guide](https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Linux.html).

## Install Open COBOL ESQL 4J

Run the following commands.

```sh
./configure --prefix=/usr/
make
make install
```

Then, add `/usr/lib/Open-COBOL-ESQL-4J/ocesql4j.jar` to $CLASSPATH.