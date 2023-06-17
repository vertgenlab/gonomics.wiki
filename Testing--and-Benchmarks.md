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

# References
- [Go Testing Package Documentation](https://golang.org/pkg/testing/)
- [How to Write Go Code](https://golang.org/doc/code.html#Testing)
- [Go Test Tutorial](https://ieftimov.com/post/testing-in-go-table-driven-tests/)