# **Xerxes_Object_Base.cs**

The internal abstraction of Xerxes_Object<TThis>
At this level, generic self referencing for enforcing correct associations are unnecessary. An example context which does not need generic self referencing is Linking. (see Xerxes_Linker.cs)

## Streamline Management

The definitions for managing streamlines within Xerxes_Objects are found in Xerxes_Object_Base.

Here engine objects can declare Receivers or Extenders on either Upstreams or Downstreams. (see Streamline Management)

## Sealing

Sealed objects cannot have their streamlines or global ancestry modified. In other words, new communications between this object and others cannot be made, and this object cannot acquire any new descendants. In a sense, a sealed object is immutable.