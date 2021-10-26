# **Xerxes_Object<TThis>**

All engine objects that depend on streamlines inherit from Xerxes_Object<TThis> where TThis is strictly a self referencing generic. Any invalid generics supplied to TThis will result in a Critical Error. (See Error Management)

## Associations

Beyond inheriting from just Xerxes_Object<TThis> engine objects will also inherit from IXerxes_Descendant_Of<X> and IXerxes_Ancestor_Of<X> where X is any engine object inheriting from Xerxes_Object<X>. These interfaces require no implementation.

Objects that inherit from IXerxes_Descendant_Of<X> enforce the requirement that they can only associate _underneath_ objects of type X.
Likewise, objects that inherit from IXerxes_Ancestor_Of<X> enforce the requirement that they only associate _over_ objects of type X.

These generic attributes must be shown both ways. In other words, whatever object you are a IXerxes_Descendant_Of<A>, that object you're referring to must be an IXerxes_Ancestor_Of<B>. Where A is the type of the object you wish to be a descendant of, and B is your object's enclosing type.

### Casting to more abstract types.

To allow for a range of associations, either underneath or over (Ancestor/Descendant) it is recommended to create a class inheriting from Xerxes_Object<TThis> and to have that be your "implicit descendant." Then have all objects that qualify, inherit from that new type.

For example, to let any Game_Object_Component associate under Game_Object:
* Game_Object is IXerxes_Ancestor_Of<Game_Object_Component>
* Game_Object_Component is IXerxes_Descendant_Of<Game_Object>

Both Transform_Component and Sprite_Render_Component can associate under Game_Object without Game_Object being an explicit ancestor of either because both Transform_Component and Sprite_Render_Component inherit from Game_Object_Component.

**Why things are done this way:**
To help enforce legal associations as compilation errors. Since illegal associations will likely cause undesirable behavior worst case, or is best case hacky and bad practice.