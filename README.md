# DNA Sequence Toolkit

A simple website for analysing DNA sequences. Paste a sequence (plain text or FASTA) and get instant results. It runs fully in your browser, and nothing is uploaded.

## Features
- **GC and AT content** with base composition bars (A, T, G, C)
- **Complement and reverse complement**
- **Transcription** to mRNA from the coding strand, and RNA from the template strand
- **Translation to protein** in all six reading frames
- **ORF finder** that searches all six frames from ATG to a stop codon, with an adjustable minimum length
- Copy buttons, a built-in example sequence, and dark mode

## How to use
1. Open the live site: https://your-username.github.io/dna-sequence-toolkit/
2. Paste your DNA sequence, or click **Load example**.
3. Read the results, change the reading frame, or adjust the minimum ORF length.

## Run on your computer
Download `index.html` and open it in any browser. No installation needed.

## Notes
- Uses the standard genetic code.
- RNA letters (U) are converted to T. Ambiguous bases (N, R, Y and others) are kept, and codons with them translate to X.
- Built with plain HTML, CSS and JavaScript, with no dependencies.

## Disclaimer
This is a learning and quick-check tool. It is not for clinical or diagnostic use.

## License
MIT
