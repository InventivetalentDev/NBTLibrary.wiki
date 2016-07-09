## Reading NBT (NBTInputStream)
```java
try (NBTInputStream in = new NBTInputStream(new FileInputStream(new File("myNbtFile.nbt")))) {
	NBTTag tag = in.readNBTTag();// This is usually a CompoundTag
	// Do stuff with the read tag
} catch (Exception e) {
	e.printStackTrace();
}
```  

## Writing NBT (NBTOutputStream)
```java
try (NBTOutputStream out = new NBTOutputStream(new FileOutputStream("myNbtFile.nbt"))) {
	StringTag exampleTag = new StringTag("foo", "bar");
	out.writeTag(exampleTag);
} catch (Exception e) {
	e.printStackTrace();
}
```