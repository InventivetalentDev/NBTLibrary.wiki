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
	CompoundTag compoundTag = new CompoundTag();
	compoundTag.set("foo", new StringTag("foo", "bar"));
	out.writeTag(compoundTag);
} catch (Exception e) {
	e.printStackTrace();
}
```