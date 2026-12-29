# Minor Planet Center Reader #

[![Build Status](https://travis-ci.org/wselwood/gompcreader.svg?branch=master)](https://travis-ci.org/wselwood/gompcreader)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/emilyselwood/gompcreader/blob/master/LICENSE.md)
[![Docs](https://img.shields.io/badge/docs-godoc.org-blue.svg)](https://godoc.org/github.com/emilyselwood/gompcreader)

## Overview ##

Simple Go library to read the minor planet center data files.

The go docs should be reasonable. If some thing doesn't seem to work please raise a bug.

The expected input files can be obtained here: http://www.minorplanetcenter.net/iau/MPCORB.html Either the gziped or unzipped files should work automatically, file type detection is done by simple file extension only.

## Example ##

```
package main

import (
	"flag"
	"fmt"
	"io"
	"log"

	"github.com/emilyselwood/gompcreader"
)

var inputfile = flag.String("in", "", "the minor planet center file to read")

func main() {

	flag.Parse()

	if *inputfile == "" {
		log.Fatal("No input file provided. Use the -in /path/to/file")
	}

	mpcReader, err := gompcreader.NewMpcReader(*inputfile)
	if err != nil {
		log.Fatal("error creating mpcReader ", err)
	}
	defer mpcReader.Close()

	var count int64
	result, err := mpcReader.ReadEntry()
	for err == nil {
		fmt.Printf("%s:%s\n", result.ID, result.ReadableDesignation)
		result, err = mpcReader.ReadEntry()
		count = count + 1
	}

	if err != nil && err != io.EOF {
		log.Fatal(fmt.Sprintf("error reading line %d\n", count), err)
	}

	fmt.Printf("read %d records\n", count)
}

```

## Reading from a stream ##

Use `NewReader` for uncompressed data from any `io.Reader`. For example, to
read the first record from standard input:

```go
mpcReader := gompcreader.NewReader(os.Stdin)
planet, err := mpcReader.ReadEntry()
if err != nil {
    log.Fatal(err)
}
fmt.Println(planet.ReadableDesignation)
```

The caller owns the input stream. Calling `mpcReader.Close()` leaves it open.
