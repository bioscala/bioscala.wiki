The **Sequence Module** in BioScala provides **high-level abstractions** for working with biological sequences, including DNA, RNA, and protein sequences. Whether you're analyzing, manipulating, or translating sequences, this module offers **immutable, type-safe tools** to simplify your workflows.  

---

## **Key Features**  

- **Sequence Representation**: Immutable, type-safe sequences for DNA, RNA, and proteins.  
- **Transcription & Translation**: Convert DNA to RNA and RNA to protein sequences.  
- **Sequence Manipulation**: Slice, concatenate, and modify sequences.  
- **Metadata Management**: Attach attributes (e.g., IDs, descriptions) to sequences.  

---

## **Examples**  

### **1. Creating a DNA Sequence**  
You can create a DNA sequence from a string or a list of nucleotides.  

```scala
import bio.sequence.DNA.DNASequence
import bio.nucleotide.DNA._

val dnaSequence1 = DNASequence("ATGGCCATTGTAATGGGCCGCTGAA")
val dnaSequence2 = DNASequence(List(A, T, G, G, C, C))

println(dnaSequence1)  // Output: ATGGCCATTGTAATGGGCCGCTGAA
println(dnaSequence2)  // Output: ATGGCC
```  

---

### **2. Transcribing DNA to RNA**  
Convert a DNA sequence to an RNA sequence.  

```scala
import bio.sequence.DNA.DNASequence
import bio.sequence.actions.SequenceTranscription._

val dnaSequence = DNASequence("ATGGCCATTGTAATGGGCCGCTGAA")
val rnaSequence = dnaSequence.transcribe()

println(rnaSequence)  // Output: AUGGCCAUUGUAAUGGGCCGCUGAA
```  

---

### **3. Translating RNA to Protein**  
Convert an RNA sequence to a protein sequence.  

```scala
import bio.sequence.RNA.RNASequence
import bio.sequence.actions.SequenceTranslation._

val rnaSequence = RNASequence("AUGGCCAUUGUAAUGGGCCGCUGAA")
val proteinSequence = SequenceTranslation.translate(rnaSequence.seq)

println(proteinSequence)  // Output: MAIVMGR*
```  

---

### **4. Slicing a Sequence**  
Extract a subsequence from a larger sequence.  

```scala
import bio.sequence.DNA.DNASequence

val dnaSequence = DNASequence("ATGGCCATTGTAATGGGCCGCTGAA")
val subsequence = dnaSequence.slice(2, 8)

println(subsequence)  // Output: GGCCAT
```  

---

### **5. Attaching Metadata to a Sequence**  
Attach attributes (e.g., IDs, descriptions) to sequences.  

```scala
import bio.attribute._
import bio.sequence.DNA.DNASequence

val dnaSequence = DNASequence("ATGGCCATTGTAATGGGCCGCTGAA")
  .attrAdd(List(Id("seq1"), Description("Example DNA sequence")))

println(dnaSequence.id)  // Output: seq1
println(dnaSequence.description)  // Output: Example DNA sequence
```  

---

## **API Reference**  

### **Classes & Objects**  
- **`DNASequence`**: Represents a DNA sequence.  
- **`RNASequence`**: Represents an RNA sequence.  
- **`Sequence[T]`**: Generic sequence class for DNA, RNA, and proteins.  

### **Key Methods**  
- **`transcribe`**: Convert DNA to RNA.  
- **`translate`**: Convert RNA to protein.  
- **`slice`**: Extract a subsequence.  
- **`attrAdd`**: Attach metadata to a sequence.  

---

## **Next Steps**  

- Explore the **[Nucleotide Module](Nucleotide-Module)** to learn how to align sequences.  
- Check out the **[Alignment Module](Alignment-Module)** for tools to manage metadata.  
- Join the community and help us improve BioScala!  

---

**BioScala Team**  
[GitHub](https://github.com/bioscala)