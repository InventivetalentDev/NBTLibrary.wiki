# NBT Annotations

This library includes annotations to easily assign NBT data to fields and methods.  

## NBTHandler
Start by creating a [`AnnotatedNBTHandler`](http://ci.inventivetalent.org/job/NBTLibrary/javadoc/org/inventivetalent/nbt/annotation/AnnotatedNBTHandler.html) for the class you want to (de)serialize 

```java
import org.inventivetalent.nbt.annotation.AnnotatedNBTHandler;

public class AnnotationExample {

	private AnnotatedNBTHandler nbtHandler;

	public AnnotationExample() {
		this.nbtHandler = new AnnotatedNBTHandler(this);
	}

}
```  

Whenever you read/write NBT and you want to include the annotations, notify the handler:
```java
import org.inventivetalent.nbt.annotation.AnnotatedNBTHandler;
import org.inventivetalent.nbt.stream.NBTInputStream;
import org.inventivetalent.nbt.stream.NBTOutputStream;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;

public class AnnotationExample {

	private AnnotatedNBTHandler nbtHandler;

	public AnnotationExample() {
		this.nbtHandler = new AnnotatedNBTHandler(this);
	}

	public void read() {
		try (NBTInputStream in = new NBTInputStream(new FileInputStream(new File("myNbtFile.nbt")))) {
			CompoundTag compoundTag = (CompoundTag) in.readNBTTag();
			nbtHandler.onRead(compoundTag);// Notify the handler
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

	public void write() {
		try (NBTOutputStream out = new NBTOutputStream(new FileOutputStream("myNbtFile.nbt"))) {
			CompoundTag compoundTag = new CompoundTag();
			nbtHandler.onWrite(compoundTag);// Notify the handler
			out.writeTag(compoundTag);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

}
```  


## Annotation
The [`@NBT` annotation](http://ci.inventivetalent.org/job/NBTLibrary/javadoc/org/inventivetalent/nbt/annotation/NBT.html) is pretty straight forward.  
* [`value`](http://ci.inventivetalent.org/job/NBTLibrary/javadoc/org/inventivetalent/nbt/annotation/NBT.html#value--) tells it where to read/write the tag to/from. Every array element is another nested `CompoundTag`, the last element is the actual name of the Tag. (A single-string value reads/writes the Tag from/to the root Compound) If this isn't set, the field or method is used.
* [`type`](http://ci.inventivetalent.org/job/NBTLibrary/javadoc/org/inventivetalent/nbt/annotation/NBT.html#type--) is the type-id of the NBTTag. If you use regular types (e.g. String, Integer, Double, etc.) this should be detected automatically. See [`TagID`](http://ci.inventivetalent.org/job/NBTLibrary/javadoc/org/inventivetalent/nbt/TagID.html) for all types.
* [`read`](http://ci.inventivetalent.org/job/NBTLibrary/javadoc/org/inventivetalent/nbt/annotation/NBT.html#read--) and [`write`](http://ci.inventivetalent.org/job/NBTLibrary/javadoc/org/inventivetalent/nbt/annotation/NBT.html#write--) changes whether to read and write the Tag.

### Fields
```java
@NBT
private String foo = "bar";// Reads/Writes 'foo' in the root Compound

@NBT({
			 "a",
			 "b",
			 "c",
			 "foo" })
private int nestedFoo = 626172;// Reads/Writes at a -> b -> c -> foo
```
![](https://i.inventivetalent.org/2016/07/467654587d_NBTExplorer_2016-07-09_12-51-24.png)  

### Methods/Parameters
```java
@NBT("foo")
public String getFoo() {// Writes 'foo' to the root Compound
	return "BAR";
}

@NBT("foo")
public void setFoo(@NBT String foo) {// Reads 'foo' from the root Compound
	System.out.println(foo);
}
```
![](https://i.inventivetalent.org/2016/07/8f9874c061_NBTExplorer_2016-07-09_12-59-51.png)

You can also annotate parameters to read multiple tags at once
```java
@NBT({
			 "foo",
			 "a" })
public String aFoo() {
	return "aFoo";
}

@NBT({
			 "foo",
			 "b" })
public String bFoo() {
	return "bFoo";
}

@NBT({
			 "foo",
			 "c" })
public String cFoo() {
	return "cFoo";
}

@NBT("foo")// Set the base to 'foo', so the parameters can access its children
public void mixedFoo(@NBT("a") String aFoo, @NBT("b") String bFoo, @NBT("c") String cFoo) {
	System.out.println(aFoo);
	System.out.println(bFoo);
	System.out.println(cFoo);
}
```
![](https://i.inventivetalent.org/2016/07/db504806fa_NBTExplorer_2016-07-09_12-59-34.png)