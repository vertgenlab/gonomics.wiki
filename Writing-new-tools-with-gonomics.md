## **Building new command line tools with gonomics packages**

*An example of this code and testing structure can be found in `gonomics/cmd/newTool`*

Go syntax requires that any function that will be used outside of a single package must begin with a capitalized letter. If there is a function you would like to utilize differently than any of our current tools, first make sure that it would be accessible to the cmd directory by checking its capitalization. 

- `FuncToDoThings` not `funcToDoThings` in its package

Generally, in gonomics we have a package for a file type where we have an implementation as a struct in our code base. So if you plan to read in a file, look for a package in gonomics with that file type as its name. 

- `gonomics/bed` if you wanted to read in a bed file.

These packages will have read and write functions as well as some other useful tools within them. All you would have to do from there to read in a bed file is import the package into your newTool.go file in the command directory.

```golang

//gonomics/cmd/newTool.go

package main //required if working in the cmd directory, for packages this will say "package packageName"

import (
	"github.com/vertgenlab/gonomics/bed"
)

functionForTheTool(bedFile string){ //this is an example of a function that takes in a bed file's name (type string) and reads it. Notice there are no return arguments.
	bedRecords := bed.Read(bedFile)
}
```

Let's say you wanted to use this command to read in a bed file and create an amino acid code from each of its regions. That function may look something like this:

```golang

//gonomics/cmd/newTool.go

package main

import ( //go formatting requires these to be written in alphabetical order
   "flag"
   "fmt"
   "github.com/vertgenlab/gonomics/bed"
   "github.com/vertgenlab/gonomics/dna"
   "github.com/vertgenlab/gonomics/fasta"
   "log"
)

func functionForTheTool(bed string, fasta string, output string) { //again, the inputs are file names so they are read as strings for the argument specification. Since we are writing out a file there is no return argument.
	bedSeq := make([][]dna.Base, len(bed))
	aaSeq := make([][]dna.AminoAcid, len(bed))
	var outRecord []string
	bedRecords := bed.Read(bed)
	fastaRecord := fasta.Read(fasta)

	for i := range bedRecords { //go through each line of the bed
		for j := range fastaRecord[0].Seq { //this assumes one fasta record in the file, and we are looping through each base of that record
			if bedRecords[i].ChromStart <= j && j < bedRecords[i].ChromEnd { //if the position in the fasta is the coordinates of a bed record
				bedSeq[i] = append(bedSeq[i], fastaRecord[0].Seq[j]) //add the sequence to a file containing the sequences of each bed
			}
		}
		aaSeq[i] = append(aaSeq[i], dna.TranslateSeq(bedSeq[i])...) //take each sequence from a bed and translate all of them into amino acids
	}

	for k := range aaSeq { //in order to write this out in a human-readable format we need to translate again from amino acid (coded as a byte) into a string, so for each amino acid sequence that we found
		for l := range aaSeq[k] { //go through each individual amino acid
			outRecord = append(outRecord, dna.AminoAcidToString(aaSeq[k][l])) //make each byte into a string and store it in outRecord
		}
	}

	fileio.Write(output, outRecord) //write outRecord to our output file name from the arguments at the function declaration.

}

func usage() { //you will find this in every command line tool in gonomics, this specifies syntax and the order of the inputs. If you are working with a function where you want to introduce options, this would stay the same and in the main function you would specify the options, their default values, and their usage messages. See any command tool to see an example.
	fmt.Print(
		"newTool - takes a bed and fasta and converts the bed sequences into amino acid sequences\n" +
			"Usage:\n" +
			"newTool bedFile fastaFile\n" +
			"options:\n")
	flag.PrintDefaults()
}

func main() { //this function determines errors when running the command. If the number of arguments doesn't match, the input type (string vs bool, etc.) an error will be reported.
	var expectedNumArgs int = 3

	flag.Usage = usage
	log.SetFlags(log.Ldate | log.Ltime | log.Lshortfile)
	flag.Parse()

	if len(flag.Args()) != expectedNumArgs {
		flag.Usage()
		log.Fatalf("Error: expecting %d arguments, but got %d\n",
			expectedNumArgs, len(flag.Args()))
	}

	bedFile := flag.Arg(0) //these lines specify the ordering of input
	fastaFile := flag.Arg(1)
	outFile := flag.Arg(2)

	functionForTheTool(bedFile, fastaFile, outFile) //this is that part of main where the function is actually run when you call for it, an error will be thrown by the compiler if this is not written, since the functionForTheTool will be declared but not be used anywhere.
}
```

Notice that any function that's called has the package name, a period and then a capitalized function name: `bed.Read(arguments)`

Other simple tools with extra documentation as examples are bedDistanceToChromEnds and faFilter which can each be found in the cmd directory:
- `gonomics/cmd/bedDistanceToChromEnds`
- 'gonomics/cmd/faFilter`
