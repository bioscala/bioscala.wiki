The **Attribute Module** in BioScala provides tools for managing **metadata** associated with sequences, alignments, and other biological data. Whether you're attaching IDs, descriptions, or custom annotations, this module offers **immutable, type-safe abstractions** to keep your data organized and accessible.  

---

## **Key Features**  

- **Metadata Management**: Attach IDs, descriptions, and custom attributes to sequences.  
- **Querying**: Retrieve specific attributes or filter sequences based on metadata.  
- **Extensibility**: Define custom attribute types for specialized use cases.  

---

## **Examples**  

### **1. Attaching Attributes to a Sequence**  
You can attach metadata (e.g., IDs, descriptions) to sequences using the `Attribute` class.  

```scala
import bio.attribute._
import bio.sequence.DNA.DNASequence

val dnaSequence = DNASequence("ATGGCCATTGTAATGGGCCGCTGAA")
val sequenceWithAttributes = dnaSequence.attrAdd(List(Id("seq1"), Description("Example DNA sequence")))

println(sequenceWithAttributes.id)  // Output: seq1
println(sequenceWithAttributes.description)  // Output: Example DNA sequence
```  

---

### **2. Querying Attributes**  
Retrieve specific attributes or filter sequences based on metadata.  

```scala
import bio.attribute._
import bio.sequence.DNA.DNASequence

val dnaSequence = DNASequence("ATGGCCATTGTAATGGGCCGCTGAA")
  .attrAdd(List(Id("seq1"), Description("Example DNA sequence")))

// Retrieve the ID
val id = dnaSequence.attribFirst(GetId)
println(id)  // Output: Some(seq1)

// Retrieve the description
val description = dnaSequence.attribFirst(GetDescription)
println(description)  // Output: Some(Example DNA sequence)
```  

---

### **3. Custom Attributes**  
Define and attach custom attributes to sequences.  

```scala
import bio.attribute._

// Define a custom attribute
case class CustomAttribute(value: String) extends Attribute {
  def send(msg: Message): (StatusMessage, Any) = msg match {
    case GetCustomAttribute => (Ok, value)
    case _ => (UnknownMessage, value)
  }
}

// Attach the custom attribute to a sequence
val dnaSequence = DNASequence("ATGGCCATTGTAATGGGCCGCTGAA")
  .attrAdd(CustomAttribute("custom_value"))

// Retrieve the custom attribute
val customValue = dnaSequence.attribFirst(GetCustomAttribute)
println(customValue)  // Output: Some(custom_value)
```  

---

## **API Reference**  

### **Classes & Objects**  
- **`Attribute`**: Base class for all metadata attributes.  
- **`Id`**: Represents a sequence ID.  
- **`Description`**: Represents a sequence description.  
- **`AttributeAccess`**: Provides methods for querying and filtering attributes.  

### **Key Methods**  
- **`attrAdd`**: Attach attributes to a sequence.  
- **`attribFirst`**: Retrieve the first matching attribute.  
- **`attribList`**: Filter attributes based on a message.  

---

## **Next Steps**  

- Explore the **[Sequence Module](Sequence-Module)** to learn how to work with biological sequences.  
- Check out the **[Alignment Module](Alignment-Module)** for tools to align sequences.  
- Join the community and help us improve BioScala!  

---

**BioScala Team**  
[GitHub](https://github.com/bioscala)