The **Chemistry Module** in BioScala provides **type-safe representations** of biological molecules, including nucleotides, amino acids, and codons. Whether you're working with DNA, RNA, or proteins, this module offers **immutable, strongly-typed abstractions** to ensure correctness and simplify your workflows.  

---

## **Key Features**  

- **Nucleotide Representation**: Strongly-typed DNA and RNA nucleotides.  
- **Amino Acid Representation**: Type-safe amino acids with IUPAC support.  
- **Codon Representation**: Codons with associated amino acids and DNA/RNA sequences.  
- **Gap Handling**: Support for gaps in sequences and alignments.  

---

## **Examples**  

### **1. Working with DNA Nucleotides**  
Create and manipulate DNA nucleotides.  

```scala
import bio.nucleotide.DNA._

val adenine: Nucleotide = A
val cytosine: Nucleotide = C
val guanine: Nucleotide = G
val thymine: Nucleotide = T

println(adenine)  // Output: A
println(cytosine)  // Output: C
```  

---

### **2. Working with RNA Nucleotides**  
Create and manipulate RNA nucleotides.  

```scala
import bio.nucleotide.RNA._

val adenine: Nucleotide = A
val cytosine: Nucleotide = C
val guanine: Nucleotide = G
val uracil: Nucleotide = U

println(adenine)  // Output: A
println(uracil)  // Output: U
```  

---

### **3. Representing Amino Acids**  
Create and manipulate amino acids.  

```scala
import bio.chemistry.Protein._

val alanine: AminoAcid = A
val methionine: AminoAcid = M
val stopCodon: AminoAcid = *

println(alanine)  // Output: A
println(stopCodon)  // Output: *
```  

---

### **4. Working with Codons**  
Create and manipulate codons, which link amino acids to their corresponding DNA/RNA sequences.  

```scala
import bio.chemistry.Protein._
import bio.nucleotide.DNA._

val codon = Codon(Methionine, List(A, T, G))
println(codon.getAminoAcid)  // Output: Methionine
println(codon.getCodon)  // Output: List(A, T, G)
```  

---

### **5. Handling Gaps**  
Represent gaps in sequences and alignments.  

```scala
import bio.chemistry.DNA.Gap
import bio.nucleotide.DNA._

val sequenceWithGap = List(A, T, Gap, C, G)
println(sequenceWithGap)  // Output: List(A, T, -, C, G)
```  

---

## **API Reference**  

### **Classes & Objects**  
- **`Nucleotide`**: Base class for DNA and RNA nucleotides.  
- **`AminoAcid`**: Represents proteinogenic amino acids.  
- **`Codon`**: Links amino acids to their corresponding DNA/RNA sequences.  
- **`Gap`**: Represents gaps in sequences and alignments.  

### **Key Methods**  
- **`getAminoAcid`**: Retrieve the amino acid associated with a codon.  
- **`getCodon`**: Retrieve the DNA/RNA sequence associated with a codon.  

---

## **Next Steps**  

- Explore the **[Attribute Module](Attribute-Module)** to learn how to work with biological sequences.  
- Check out the **[Nucleotide Module](Nucleotide-Module)** for tools to align sequences.  
- Join the community and help us improve BioScala!  

---

**BioScala Team**  
[GitHub](https://github.com/bioscala)