## **Building new command line tools with gonomics packages**

*An example of this code and testing structure can be found in `gonomics/cmd/newTool`*

Go syntax requires that any function that will be used outside of a single package must begin with a capitalized letter. If there is a function you would like to utilize differently than any of our current tools, first make sure that it would be accessible to the cmd directory by checking its capitalization. 

- `FuncToDoThings` not `funcToDoThings` in its package

Generally, in gonomics we have a package for a file type where we have an implementation as a struct in our code base. So if you plan to read in a file, look for a package in gonomics with that file type as its name. 

- `gonomics/bed` if you wanted to read in a bed file.

These packages will have read and write functions as well as some other useful tools within them. All you would have to do from there to read in a bed file is import the package into your newTool.go file in the command directory.

```golang

//gonomics/cmd/newTool.go

package main

import (
	"github.com/vertgenlab/gonomics/bed"
)

functionForTheTool(arguments){
	bedRecords := bed.Read(bedFileFromArguments)
}
```

Let's say you wanted to use this command to read in a bed file and create an amino acid code from each of its regions. That function may look something like this:

```golang

//gonomics/cmd/newTool.go

func functionForTheTool(bed string, fasta string, output string) {
	bedSeq := make([][]dna.Base, len(bed))
	aaSeq := make([][]dna.AminoAcid, len(bed))
	var outRecord []string
	bedRecords := bed.Read(bed)
	fastaRecord := fasta.Read(fasta)

	for i := range bedRecords {
		for j := range fastaRecord[0].Seq { //this assumes one fasta record in the file
			if bedRecords[i].ChromStart <= j && j < bedRecords[i].ChromEnd {
				bedSeq[i] = append(bedSeq[i], fastaRecord[0].Seq[j])
			}
		}
		aaSeq[i] = append(aaSeq[i], dna.TranslateSeq(bedSeq[i])...)
	}

	for k := range aaSeq {
		for l := range aaSeq[k] {
			outRecord = append(outRecord, dna.AminoAcidToString(aaSeq[k][l]))
		}
	}

	fileio.Write(output, outRecord)

}

func usage() {
	fmt.Print(
		"newTool - takes a bed and fasta and converts the bed sequences into amino acid sequences\n" +
			"Usage:\n" +
			"newTool bedFile fastaFile\n" +
			"options:\n")
	flag.PrintDefaults()
}

func main() {
	var expectedNumArgs int = 3

	flag.Usage = usage
	log.SetFlags(log.Ldate | log.Ltime | log.Lshortfile)
	flag.Parse()

	if len(flag.Args()) != expectedNumArgs {
		flag.Usage()
		log.Fatalf("Error: expecting %d arguments, but got %d\n",
			expectedNumArgs, len(flag.Args()))
	}

	bedFile := flag.Arg(0)
	fastaFile := flag.Arg(1)
	outFile := flag.Arg(2)

	functionForTheTool(bedFile, fastaFile, outFile)
}
```

Notice that any function that's called has the package name, a period and then a capitalized function name: `bed.Read(arguments)`
