The **Nucleotide Module** in BioScala provides **type-safe representations** of DNA and RNA nucleotides. Whether you're building sequences, performing alignments, or analyzing genetic data, this module offers **immutable, strongly-typed abstractions** to ensure correctness and simplify your workflows.  

---

## **Key Features**  

- **DNA Nucleotides**: Strongly-typed representations of A, T, C, and G.  
- **RNA Nucleotides**: Strongly-typed representations of A, U, C, and G.  
- **IUPAC Support**: Ambiguous nucleotide symbols (e.g., R = A/G).  
- **Gap Handling**: Support for gaps in sequences and alignments.  

---

## **Examples**  

### **1. Working with DNA Nucleotides**  
Create and manipulate DNA nucleotides.  

```scala
import bio.nucleotide.DNA._

val adenine: Nucleotide = A
val thymine: Nucleotide = T
val cytosine: Nucleotide = C
val guanine: Nucleotide = G

println(adenine)  // Output: A
println(thymine)  // Output: T
```  

---

### **2. Working with RNA Nucleotides**  
Create and manipulate RNA nucleotides.  

```scala
import bio.nucleotide.RNA._

val adenine: Nucleotide = A
val uracil: Nucleotide = U
val cytosine: Nucleotide = C
val guanine: Nucleotide = G

println(adenine)  // Output: A
println(uracil)  // Output: U
```  

---

### **3. Handling Ambiguous Nucleotides (IUPAC)**  
Use IUPAC symbols to represent ambiguous nucleotides.  

```scala
import bio.chemistry.DNA._

val ambiguousNucleotide = N  // N = A/T/C/G
println(ambiguousNucleotide)  // Output: N
```  

---

### **4. Handling Gaps**  
Represent gaps in sequences and alignments.  

```scala
import bio.chemistry.DNA.Gap
import bio.nucleotide.DNA._

val sequenceWithGap = List(A, T, Gap, C, G)
println(sequenceWithGap)  // Output: List(A, T, -, C, G)
```  

---

### **5. Converting Between DNA and RNA**  
Convert DNA nucleotides to RNA nucleotides during transcription.  

```scala
import bio.nucleotide.DNA._
import bio.nucleotide.RNA._

val dnaNucleotide: DNA.Nucleotide = T
val rnaNucleotide: RNA.Nucleotide = dnaNucleotide match {
  case DNA.A => RNA.A
  case DNA.T => RNA.U
  case DNA.C => RNA.C
  case DNA.G => RNA.G
}

println(rnaNucleotide)  // Output: U
```  

---

## **API Reference**  

### **Classes & Objects**  
- **`DNA.Nucleotide`**: Represents DNA nucleotides (A, T, C, G).  
- **`RNA.Nucleotide`**: Represents RNA nucleotides (A, U, C, G).  
- **`Gap`**: Represents gaps in sequences and alignments.  

### **Key Methods**  
- **`toString`**: Convert a nucleotide to its string representation.  
- **`toChar`**: Convert a nucleotide to its character representation.  

---

**BioScala Team**  
[GitHub](https://github.com/bioscala)