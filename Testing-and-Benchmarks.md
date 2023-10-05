# Summary
This document outlines approach to writing tests and benchmarks in Gonomics repository. It should be noted that the contents of this document are meant to be guidelines which are not set in stone. These agreements/processes should be iteratively and routinely updated through collaborative discussions.

# Testing
Here are a few guidelines to follow when writing golang tests:
- File names typically end in the suffix `__test.go`
- Each test block should target a single function for testing, and ideally is named `TestFunctionName` (camel case), followed by a logical description of the test case.
- Function should either derive the expected result logically, or explain how values were arrived at. More info the better here.

nucleotide.go:

```golang
package main

import (
	"errors"
)

func NucleotideCounts(dna string) (map[string]int, error) {
	counts := map[string]int{"A": 0, "C": 0, "G": 0, "T": 0}

	for _, nucleotide := range dna {
		switch nucleotide {
		case 'A', 'C', 'G', 'T':
			counts[string(nucleotide)]++
		default:
			return nil, errors.New("invalid nucleotide")
		}
	}

	return counts, nil
}
```

nucleotide_test.go:

```golang
func TestNucleotideCounts(t *testing.T) {
	tests := []struct {
		name  string
		dna   string
		expected  map[string]int
		err bool
	}{
		{
			name:  "valid dna sequence",
			dna:   "ACGTACGT",
			expected:  map[string]int{"A": 2, "C": 2, "G": 2, "T": 2},
			err: false,
		},
		{
			name:  "invalid dna sequence",
			dna:   "ACGTXCGT",
			expected:  nil,
			err: true,
		},
		{
			name:  "empty dna sequence",
			dna:   "",
			expected:  map[string]int{"A": 0, "C": 0, "G": 0, "T": 0},
			err: false,
		},
	}

	for _, testCase := range tests {
		t.Run(tt.name, func(t *testing.T) {
			results, err := NucleotideCounts(testCase.dna)

			if testCase.err && err == nil {
				t.Error("Error: Expected an error but got none")
			}

			if !testCase.err && err != nil {
				t.Errorf("Error: %s", err.Error())
			}

			if results != testCase.expected) {
				t.Errorf("NucleotideCounts(testCase.dna) = %v, want %v", results, testCase.expected)
			}
		})
	}
}
```
# Benchmarking
Much like a test, a benchmark is also placed in a `_test.go` file in the package you wish to benchmark. It is a function that looks like this:

```golang
func BenchmarkNucleotideCounts(b *testing.B) {
    testCases := []struct {
        name string
        dna  string
    }{
        {"10 characters", "ACGTACGTAC"},
        {"100 characters", strings.Repeat("ACGT", 25)},
        {"1000 characters", strings.Repeat("ACGT", 250)},
        // Add more cases as needed
    }

    for _, tc := range testCases {
        b.Run(tc.name, func(b *testing.B) {
            for i := 0; i < b.N; i++ {
                NucleotideCounts(tc.dna)
            }
        })
    }
}
```
To run benchmark in command line terminal:
```bash
go test -bench=.
```
Here are a few useful flags you can use when running tests or benchmarks in Go
- **-bench**: It is used to specify which benchmarks to run. The value is a regular expression that matches the benchmarks you want to execute. For instance, `go test -bench=.` runs all benchmarks in the package.

- **-benchmem**: This flag provides memory allocation statistics for your benchmarks. It will print two additional columns in your benchmarking output: allocs/op and B/op. 

    - `B/op`: This column shows the number of bytes allocated per operation. So, if your benchmark processes a certain amount of data, you would ideally want this number to be proportional to that amount of data, not to the number of operations. 
    - `allocs/op`: This column shows the number of allocations per operation. In general, the fewer allocations, the better.

- **-run**: This flag is used to specify which tests to run, similar to the `-bench` flag but for tests rather than benchmarks. For example, `go test -run TestAdd` would run only the `TestAdd` test.

- **-v**: This flag enables verbose output when running tests. When the `-v` flag is set, Go will print the name of each test and whether it passed. Without this flag, Go only reports failing tests.

- **-benchtime**: This flag allows you to specify how long each benchmark should be run. By default, each benchmark is run for a minimum of 1 second, although this could be longer if the package's tests take longer to run. The value is a duration, and may include units. For example, `go test -bench=. -benchtime=1m` would run all benchmarks in the package for 1 minute each.

- **-cpuprofile**: This flag is used to write a CPU profile to the specified file before exiting. The file can then be analyzed with `go tool pprof` to determine which functions are using the most CPU time. 

- **-memprofile**: This flag is similar to `-cpuprofile`, but it writes a memory profile to the specified file before exiting. It can also be analyzed with `go tool pprof` to determine where
# References
- [Go Testing Package Documentation](https://golang.org/pkg/testing/)
- [How to Write Go Code](https://golang.org/doc/code.html#Testing)
- [Go Test Tutorial](https://ieftimov.com/post/testing-in-go-table-driven-tests/)

# CICD

Github actions will run an automated workflow to test and run style checks on new code checked in. Workflows normally would be triggered using on: push or on: pull_request won't be triggered if you add any of the following strings to the commit message in a push, or the HEAD commit of a pull request:
- `[skip ci]`
- `[ci skip]`
- `[no ci]`
- `[skip actions]`
- `[actions skip]`

Reference: [Skipping Workflow Runs](https://docs.github.com/en/actions/managing-workflow-runs/skipping-workflow-runs)
