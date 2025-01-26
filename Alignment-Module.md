# **Alignment Module**  

The **Alignment Module** in BioScala provides tools for working with **sequence alignments**, including pairwise alignments, sparse alignments, and filtering. Whether you're aligning DNA, RNA, or protein sequences, this module offers **immutable, type-safe abstractions** to simplify your workflows.  

---

## **Key Features**  

- **Pairwise Alignment**: Align two sequences using basic algorithms.  
- **Sparse Alignment**: Work with alignments containing gaps and ambiguous symbols.  
- **Filtering**: Remove low-quality rows or columns from alignments.  

---

## **Examples**  

### **1. Pairwise Alignment**  
Pairwise alignment compares two sequences to identify similarities and differences.  

```scala
import bio.alignment.PairwiseAlignment
import bio.nucleotide.DNA._

val seq1 = List(A, C, G, T)
val seq2 = List(A, G, G, T)

val alignment = PairwiseAlignment.align(seq1, seq2)
println(alignment)  // Output: List((A,A), (C,G), (G,G), (T,T))
```  

---

### **2. Sparse Alignment**  
Sparse alignments allow for gaps and ambiguous symbols, making them ideal for real-world data.  

```scala
import bio.alignment.SparseAlignment
import bio.nucleotide.DNA._

val alignment: List[List[NTSymbol]] = List(
  List(A, C, G, T, Gap),
  List(A, Gap, G, T, C)
)

println(alignment)
// Output:
// List(
//   List(A, C, G, T, Gap),
//   List(A, Gap, G, T, C)
// )
```  

---

### **3. Filtering Sparse Alignments**  
Remove rows or columns with too many gaps or ambiguous symbols.  

```scala
import bio.alignment.SparseAlignment
import bio.nucleotide.DNA._

val alignment: List[List[NTSymbol]] = List(
  List(A, C, G, T, Gap),
  List(A, Gap, G, T, C)
)

// Remove rows with fewer than 2 non-gap symbols
val (filteredAlignment, removedRows) = SparseAlignment.removeSparseRows(alignment, minSymbols = 2)

println(filteredAlignment)
// Output:
// List(
//   List(A, C, G, T, Gap),
//   List(A, Gap, G, T, C)
// )

println(removedRows)  // Output: List()
```  

---

### **4. Transposing Alignments**  
Convert rows to columns and vice versa for easier analysis.  

```scala
import bio.alignment.SparseAlignment
import bio.nucleotide.DNA._

val alignment: List[List[NTSymbol]] = List(
  List(A, C, G),
  List(T, Gap, C)
)

val transposed = SparseAlignment.transpose(alignment)
println(transposed)
// Output:
// List(
//   List(A, T),
//   List(C, Gap),
//   List(G, C)
// )
```  

---

## **API Reference**  

### **Classes & Objects**  
- **`SparseAlignment`**: Tools for working with sparse alignments.  
- **`PairwiseAlignment`**: Tools for pairwise sequence alignment.  

### **Key Methods**  
- **`removeSparseRows`**: Filter rows with too many gaps.  
- **`transpose`**: Convert rows to columns and vice versa.  
- **`align`**: Perform pairwise alignment of two sequences.  

---

## **Next Steps**  

- Explore the **[Attribute Module](Attribute-Module)** to learn how to manage metadata for alignments.  
- Check out the **[Sequence Module](Sequence-Module)** for high-level sequence abstractions.  
- Join the community and help us improve BioScala!  

---

**BioScala Team**  
[GitHub](https://github.com/bioscala)