# Developer notes

While working on https://github.com/godotengine/godot-cpp/pull/1977

At the current state AI would not help immediately generate a natvis entry for such complicated types as `godot::` ones.
In future any change in the memory layout of a supported type would require adjustments of the natvis.

	Approach:
	1. For each type, inspect `opaque` bytes in LLDB using `memory read -size 8 -count N -format address` on
	   the address stored in opaque (e.g. `*(void**)demo_type.opaque`) to map the actual field layout.
	2. Verify specific field values match known test data (e.g. array size=1, int value=42, string content).
	3. Write natvis expressions only after the field offsets are confirmed.

	Evaluator constraints (JetBrains natvis engine, I haven't checked anything else):
	- Supports: reinterpret_cast, pointer arithmetic on built-in types, array indexing ([n]), Intrinsics
	- Does NOT support: calling member functions (e.g. size())
	- Nested type visualizers work: `{*(godot::String*)(opaque+8)}` delegates to the String natvis entry

	Patterns used:
	- Opaque wrapper types (String, StringName, Array, Dictionary, ...): cast opaque slice to the
	  godot-cpp type pointer — `*(godot::TypeName*)(opaque+N)` — and let that type's natvis handle display
	- Engine heap-allocated types stored as pointer (Transform2D, AABB, Basis, ...): double-deref —
	  `**(godot::TypeName**)(opaque+N)`
	- Engine internals without a godot-cpp wrapper (ArrayPrivate, CowData, HashMap): use raw
	  reinterpret_cast + index arithmetic, document offsets with a comment verified by LLDB


# Sample data

```
        // --- demo: An instance of every type for debugger inspection ---
        String            demo_string            = String("hello world");
        StringName        demo_string_name       = StringName("demo_string_name");
        NodePath          demo_node_path         = NodePath("Node/Child/Grandchild");
        RID               demo_rid               = RID();
        Callable          demo_callable          = Callable();
        Signal            demo_signal            = Signal();
        Vector2           demo_vector2           = Vector2(1.0f, 2.0f);
        Vector2i          demo_vector2i          = Vector2i(3, 4);
        Rect2             demo_rect2             = Rect2(10, 20, 100, 50);
        Rect2i            demo_rect2i            = Rect2i(10, 20, 100, 50);
        Vector3           demo_vector3           = Vector3(1.0f, 2.0f, 3.0f);
        Vector3i          demo_vector3i          = Vector3i(4, 5, 6);
        Transform2D       demo_transform2d       = Transform2D(0.5f, Vector2(10, 20));
        Vector4           demo_vector4           = Vector4(1.0f, 2.0f, 3.0f, 4.0f);
        Vector4i          demo_vector4i          = Vector4i(5, 6, 7, 8);
        Plane             demo_plane             = Plane(Vector3(0, 1, 0), 5.0f);
        Quaternion        demo_quaternion        = Quaternion(Vector3(0, 1, 0), 0.785f);
        AABB              demo_aabb              = AABB(Vector3(-1, -2, -3), Vector3(4, 5, 6));
        Basis             demo_basis             = Basis(Quaternion(Vector3(1, 0, 0), 0.5f));
        Transform3D       demo_transform3d       = Transform3D(demo_basis, Vector3(10, 20, 30));
        Projection        demo_projection        = Projection::create_perspective(60.0f, 1.77f, 0.1f, 1000.0f);
        Color             demo_color             = Color(0.2f, 0.4f, 0.8f, 1.0f);
        Dictionary        demo_dictionary        = Dictionary(); demo_dictionary["name"]    = demo_string;
        Array             demo_array             = Array(); demo_array.push_back(1);
        PackedByteArray   demo_packed_byte       = PackedByteArray(); demo_packed_byte.push_back(0xDE);
        PackedInt32Array  demo_packed_int32      = PackedInt32Array(); demo_packed_int32.push_back(1);
        PackedInt64Array  demo_packed_int64      = PackedInt64Array(); demo_packed_int64.push_back(100LL);
        PackedFloat32Array demo_packed_float32   = PackedFloat32Array(); demo_packed_float32.push_back(1.1f);
        PackedFloat64Array demo_packed_float64   = PackedFloat64Array(); demo_packed_float64.push_back(1.11);
        PackedStringArray demo_packed_string     = PackedStringArray();
        demo_packed_string.push_back(String("alpha"));
        PackedVector2Array demo_packed_vector2   = PackedVector2Array();
        demo_packed_vector2.push_back(Vector2(1, 2));
        PackedVector3Array demo_packed_vector3   = PackedVector3Array();
        demo_packed_vector3.push_back(Vector3(1, 2, 3));
        PackedVector4Array demo_packed_vector4   = PackedVector4Array();
        demo_packed_vector4.push_back(Vector4(1, 2, 3, 4));
        PackedColorArray  demo_packed_color      = PackedColorArray();
        demo_packed_color.push_back(Color(1, 0, 0, 1));
        Variant           demo_variant_nil       = Variant();
        Variant           demo_variant_bool      = Variant(true);
        Variant           demo_variant_int       = Variant((int64_t)42);
        Variant           demo_variant_float     = Variant(3.14);
        Variant           demo_variant_string    = Variant(demo_string);
        Variant           demo_variant_string_name = Variant(demo_string_name);
        Variant           demo_variant_vector2   = Variant(demo_vector2);
        Variant           demo_variant_vector3   = Variant(demo_vector3);
        Variant           demo_variant_color     = Variant(demo_color);
        Variant           demo_variant_array     = Variant(demo_array);

        // --- end demo ---
```