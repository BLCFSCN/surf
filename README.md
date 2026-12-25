bl_info = {
    "name": "CS2 Surf Ramp",
    "author": "Claude",
    "version": (2, 0, 0),
    "blender": (4, 2, 0),
    "location": "View3D > Add > Curve > CS2 Surf Rampası  |  N paneli > CS2 Surf",
    "description": "Curve boyunca CS2 surf tahtası ve player clip collider üretir",
    "category": "Add Curve",
}

import math

import bmesh
import bpy
from mathutils import Matrix

RAMP_GROUP = "CS2 Surf Ramp v2"
CLIP_GROUP = "CS2 Surf Collider v2"
CLIP_MAT = "materials/tools/toolsplayerclip.vmat"
VIS_MAT = "materials/dev/reflectivity_30.vmat"
RAMP_PREFIX = "CS2 Surf Ramp"
SEGMENTS = 8          # kavisli kesitlerde yüzey başına parça
PIPE_SEGMENTS = 12


# ---------------------------------------------------------------- yardımcılar
def get_material(name, color):
    mat = bpy.data.materials.get(name)
    if mat is None:
        mat = bpy.data.materials.new(name)
        mat.diffuse_color = color
    return mat


def add_socket(tree, name, kind, in_out="INPUT", default=None,
               min_value=None, max_value=None, subtype=None):
    s = tree.interface.new_socket(name=name, in_out=in_out, socket_type=kind)
    if subtype:
        s.subtype = subtype
    if min_value is not None:
        s.min_value = min_value
    if max_value is not None:
        s.max_value = max_value
    if default is not None:
        s.default_value = default
    return s


def node(tree, kind, x=0, y=0, **props):
    n = tree.nodes.new(kind)
    n.location = (x, y)
    for key, value in props.items():
        setattr(n, key, value)
    return n


def math_node(tree, op, a, b=None):
    n = node(tree, "ShaderNodeMath", operation=op)
    for i, v in enumerate((a, b)):
        if v is None:
            continue
        if isinstance(v, (int, float)):
            n.inputs[i].default_value = v
        else:
            tree.links.new(v, n.inputs[i])
    return n.outputs[0]


class F:
    """Node soketiyle normal sayı gibi işlem yapmayı sağlar."""
    def __init__(self, tree, value):
        self.tree, self.value = tree, value

    def _op(self, op, a, b=None):
        a, b = (v.value if isinstance(v, F) else v for v in (a, b))
        return F(self.tree, math_node(self.tree, op, a, b))

    def __add__(self, o): return self._op("ADD", self, o)
    def __radd__(self, o): return self._op("ADD", o, self)
    def __sub__(self, o): return self._op("SUBTRACT", self, o)
    def __rsub__(self, o): return self._op("SUBTRACT", o, self)
    def __mul__(self, o): return self._op("MULTIPLY", self, o)
    def __rmul__(self, o): return self._op("MULTIPLY", o, self)
    def __truediv__(self, o): return self._op("DIVIDE", self, o)
    def __neg__(self): return self * -1.0


def fn(op, name, a, b=None):
    """Aynı formül hem sayı hem soket ile çalışır."""
    if isinstance(a, F):
        return a._op(op, a, b)
    if isinstance(b, F):
        return b._op(op, a, b)
    func = {"min": min, "max": max}.get(name) or getattr(math, name)
    return func(a) if b is None else func(a, b)


def tan(a): return fn("TANGENT", "tan", a)
def sin(a): return fn("SINE", "sin", a)
def cos(a): return fn("COSINE", "cos", a)
def low(a, b): return fn("MINIMUM", "min", a, b)
def high(a, b): return fn("MAXIMUM", "max", a, b)


def side(p, bend):
    """Tepeden aşağı sağ yüzey noktaları. bend: 0 düz, 1 iç bükey, -1 dış bükey."""
    h, a = p["h"], p["a"]
    if not bend:
        return [(h / tan(a), -h)]
    points, x = [], 0.0
    for i in range(SEGMENTS):
        offset = bend * (0.5 - (i + 0.5) / SEGMENTS)
        slope = low(high(a + p["k"] * offset, math.radians(46)), math.radians(85))
        x = x + (h / SEGMENTS) / tan(slope)
        points.append((x, -h * ((i + 1) / SEGMENTS)))
    return points


def mirror(points):
    return [(-x, z) for x, z in reversed(points)]


def double(bend):
    return lambda p: [[(0.0, 0.0)] + side(p, bend) + mirror(side(p, bend))]


def half(bend, direction):
    def make(p):
        pts = [(0.0, 0.0)] + side(p, bend) + [(0.0, -p["h"])]
        return [pts if direction > 0 else mirror(pts)]
    return make


def board(bend, direction):
    """Tek yüzeyli ince tahta."""
    def make(p):
        outer = [(0.0, 0.0)] + side(p, bend)
        width = p["t"] / sin(p["a"])
        pts = outer + [(x - width, z) for x, z in reversed(outer)]
        return [pts if direction > 0 else mirror(pts)]
    return make


def thin_roof(p):
    h, a = p["h"], p["a"]
    drop = low(low(p["t"], h * 0.5) / cos(a), h * 0.9)
    w, inner = h / tan(a), (h - drop) / tan(a)
    return [[(0.0, 0.0), (w, -h), (inner, -h), (0.0, -drop), (-inner, -h), (-w, -h)]]


def flat_top(p):
    h, g = p["h"], p["g"] * 0.5
    w = g + h / tan(p["a"])
    return [[(-g, 0.0), (g, 0.0), (w, -h), (-w, -h)]]


def diamond(p):
    h = p["h"]
    w = (h * 0.5) / tan(p["a"])
    return [[(0.0, 0.0), (w, -h * 0.5), (0.0, -h), (-w, -h * 0.5)]]


def valley(p):
    """İçe bakan iki yüzey (V rampa)."""
    h, g, a = p["h"], p["g"] * 0.5, p["a"]
    drop = p["t"] / cos(a)
    w = g + h / tan(a)
    top = [(-w, h), (-g, 0.0), (g, 0.0), (w, h)]
    return [top + [(x, z - drop) for x, z in reversed(top)]]


def arc(p, start, end):
    """Merkezi (0, yarıçap) olan kalın yay; açı 0 en alt noktadır."""
    r, t = p["h"], p["t"]
    angles = [math.radians(start + (end - start) * i / PIPE_SEGMENTS)
              for i in range(PIPE_SEGMENTS + 1)]
    inner = [(r * math.sin(v), r - r * math.cos(v)) for v in angles]
    outer = [((r + t) * math.sin(v), r - (r + t) * math.cos(v)) for v in reversed(angles)]
    return inner + outer


SHAPES = {
    "İki Taraflı": double(0),
    "Sol Yüzey": half(0, -1),
    "Sağ Yüzey": half(0, 1),
    "İnce Çatı": thin_roof,
    "İnce Sol Tahta": board(0, -1),
    "İnce Sağ Tahta": board(0, 1),
    "İç Bükey İki Taraflı": double(1),
    "İç Bükey Sol": half(1, -1),
    "İç Bükey Sağ": half(1, 1),
    "İç Bükey Sol Tahta": board(1, -1),
    "İç Bükey Sağ Tahta": board(1, 1),
    "Dış Bükey İki Taraflı": double(-1),
    "Dış Bükey Sol": half(-1, -1),
    "Dış Bükey Sağ": half(-1, 1),
    "Düz Tepeli": flat_top,
    "Elmas": diamond,
    "V Rampa": valley,
    "Yarım Boru": lambda p: [arc(p, -85, 85)],
    "Çeyrek Boru Sol": lambda p: [arc(p, -85, 0)],
    "Çeyrek Boru Sağ": lambda p: [arc(p, 0, 85)],
    "Tüp (tam boru)": lambda p: [arc(p, -90, 90), arc(p, 90, 270)],
}
SAMPLE = {"h": 256.0, "a": math.radians(55), "t": 16.0, "g": 128.0, "k": math.radians(16)}


def area(points):
    return sum(x1 * z2 - x2 * z1
               for (x1, z1), (x2, z2) in zip(points, points[1:] + points[:1]))


def polygon(tree, points):
    """Verilen noktalardan kapalı bir kesit eğrisi oluşturur."""
    link = tree.links.new
    line = node(tree, "GeometryNodeMeshLine")
    line.inputs["Count"].default_value = len(points)

    switch = node(tree, "GeometryNodeIndexSwitch", data_type="VECTOR")
    while len(switch.index_switch_items) < len(points):
        switch.index_switch_items.new()
    index = node(tree, "GeometryNodeInputIndex")
    link(index.outputs[0], switch.inputs[0])
    for i, (x, z) in enumerate(points):
        xyz = node(tree, "ShaderNodeCombineXYZ")
        # Z_UP eğride kesitin +Y ekseni dünyada AŞAĞI bakar
        for axis, v in enumerate((x, -z)):
            if isinstance(v, F):
                link(v.value, xyz.inputs[axis])
            else:
                xyz.inputs[axis].default_value = v
        link(xyz.outputs[0], switch.inputs[i + 1])

    setpos = node(tree, "GeometryNodeSetPosition")
    link(line.outputs[0], setpos.inputs["Geometry"])
    link(switch.outputs[0], setpos.inputs["Position"])
    to_curve = node(tree, "GeometryNodeMeshToCurve")
    link(setpos.outputs[0], to_curve.inputs["Mesh"])
    cyclic = node(tree, "GeometryNodeSetSplineCyclic")
    link(to_curve.outputs[0], cyclic.inputs[0])
    cyclic.inputs["Cyclic"].default_value = True
    return cyclic.outputs[0]


# ---------------------------------------------------------------- node grupları
OFF_ATTR = "cs2_no_collider"


def has_node(tree, label):
    return any(n.label == label for n in tree.nodes)


def add_ramp_toggle(tree):
    """Collider tikini ekler (eski sürümle yapılmış gruplar da güncellenir)."""
    if has_node(tree, OFF_ATTR):
        return
    link = tree.links.new
    socket = add_socket(tree, "Collider", "NodeSocketBool", default=True)
    tree.interface.move(socket, 3)
    gin = next(n for n in tree.nodes if n.bl_idname == "NodeGroupInput")
    gout = next(n for n in tree.nodes if n.bl_idname == "NodeGroupOutput")
    source = gout.inputs[0].links[0].from_socket

    invert = node(tree, "FunctionNodeBooleanMath", 850, -200, operation="NOT")
    link(gin.outputs["Collider"], invert.inputs[0])
    store = node(tree, "GeometryNodeStoreNamedAttribute", 950, 0,
                 data_type="BOOLEAN", domain="FACE")
    store.label = OFF_ATTR
    store.inputs["Name"].default_value = OFF_ATTR
    link(source, store.inputs["Geometry"])
    link(invert.outputs[0], store.inputs["Value"])
    link(store.outputs[0], gout.inputs[0])


def add_clip_filter(tree):
    """Tik kapalıysa collider yüzeylerini siler."""
    if has_node(tree, OFF_ATTR):
        return
    link = tree.links.new
    gout = next(n for n in tree.nodes if n.bl_idname == "NodeGroupOutput")
    source = gout.inputs[0].links[0].from_socket
    attr = node(tree, "GeometryNodeInputNamedAttribute", 0, -200, data_type="BOOLEAN")
    attr.inputs["Name"].default_value = OFF_ATTR
    delete = node(tree, "GeometryNodeDeleteGeometry", 150, 0, domain="FACE")
    delete.label = OFF_ATTR
    link(source, delete.inputs["Geometry"])
    link(attr.outputs["Attribute"], delete.inputs["Selection"])
    link(delete.outputs[0], gout.inputs[0])


def ramp_group():
    tree = bpy.data.node_groups.get(RAMP_GROUP)
    if tree:
        return tree
    tree = bpy.data.node_groups.new(RAMP_GROUP, "GeometryNodeTree")
    tree.is_modifier = True
    link = tree.links.new

    add_socket(tree, "Geometry", "NodeSocketGeometry")
    add_socket(tree, "Geometry", "NodeSocketGeometry", "OUTPUT")
    shape_socket = add_socket(tree, "Şekil", "NodeSocketMenu")
    add_socket(tree, "Yüzey Açısı", "NodeSocketFloat", default=math.radians(55),
               min_value=math.radians(46), max_value=math.radians(80), subtype="ANGLE")
    add_socket(tree, "Yükseklik", "NodeSocketFloat", default=256.0, min_value=8.0, max_value=4096.0)
    add_socket(tree, "Kavis", "NodeSocketFloat", default=math.radians(16),
               min_value=0.0, max_value=math.radians(34), subtype="ANGLE")
    add_socket(tree, "Tepe/Taban Genişliği", "NodeSocketFloat", default=128.0, min_value=8.0, max_value=2048.0)
    add_socket(tree, "Kalınlık", "NodeSocketFloat", default=16.0, min_value=1.0, max_value=256.0)
    add_socket(tree, "Segment Uzunluğu", "NodeSocketFloat", default=64.0, min_value=4.0, max_value=1024.0)
    add_socket(tree, "Uçları Kapat", "NodeSocketBool", default=True)
    add_socket(tree, "Görsel Materyal", "NodeSocketMaterial",
               default=get_material(VIS_MAT, (0.25, 0.45, 0.8, 1.0)))

    gin = node(tree, "NodeGroupInput", -900, 0)
    gout = node(tree, "NodeGroupOutput", 1100, 0)

    params = {key: F(tree, gin.outputs[name]) for key, name in (
        ("h", "Yükseklik"), ("a", "Yüzey Açısı"), ("t", "Kalınlık"),
        ("g", "Tepe/Taban Genişliği"), ("k", "Kavis"))}
    profiles = []
    for make in SHAPES.values():
        parts = []
        for points, sample in zip(make(params), make(SAMPLE)):
            # Normaller dışa baksın diye nokta yönünü sayısal örnekten belirle
            parts.append(polygon(tree, points if area(sample) < 0 else points[::-1]))
        if len(parts) > 1:
            join = node(tree, "GeometryNodeJoinGeometry")
            for part in parts:
                link(part, join.inputs[0])
            profiles.append(join.outputs[0])
        else:
            profiles.append(parts[0])

    menu = node(tree, "GeometryNodeMenuSwitch", 200, -300, data_type="GEOMETRY")
    items = menu.enum_items if hasattr(menu, "enum_items") else menu.enum_definition.enum_items
    items.clear()
    for name in SHAPES:
        items.new(name)
    for name, profile in zip(SHAPES, profiles):
        link(profile, menu.inputs[name])
    link(gin.outputs["Şekil"], menu.inputs[0])

    resample = node(tree, "GeometryNodeResampleCurve", 100, 200)
    if "Mode" in resample.inputs:      # Blender 5.x
        resample.inputs["Mode"].default_value = "Length"
    else:                              # Blender 4.x
        resample.mode = "LENGTH"
    link(gin.outputs["Geometry"], resample.inputs["Curve"])
    link(gin.outputs["Segment Uzunluğu"], resample.inputs["Length"])

    sweep = node(tree, "GeometryNodeCurveToMesh", 450, 0)
    link(resample.outputs[0], sweep.inputs["Curve"])
    link(menu.outputs[0], sweep.inputs["Profile Curve"])
    link(gin.outputs["Uçları Kapat"], sweep.inputs["Fill Caps"])
    if "Scale" in sweep.inputs:        # Blender 5.x: Alt+S yarıçapı için
        radius = node(tree, "GeometryNodeInputRadius", 250, -100)
        link(radius.outputs[0], sweep.inputs["Scale"])

    flat = node(tree, "GeometryNodeSetShadeSmooth", 650, 0)
    link(sweep.outputs[0], flat.inputs[0])
    flat.inputs["Shade Smooth"].default_value = False
    setmat = node(tree, "GeometryNodeSetMaterial", 850, 0)
    link(flat.outputs[0], setmat.inputs["Geometry"])
    link(gin.outputs["Görsel Materyal"], setmat.inputs["Material"])
    link(setmat.outputs[0], gout.inputs["Geometry"])

    shape_socket.default_value = next(iter(SHAPES))
    add_ramp_toggle(tree)
    return tree


def clip_group():
    tree = bpy.data.node_groups.get(CLIP_GROUP)
    if tree:
        return tree
    tree = bpy.data.node_groups.new(CLIP_GROUP, "GeometryNodeTree")
    tree.is_modifier = True
    link = tree.links.new

    add_socket(tree, "Geometry", "NodeSocketGeometry")
    add_socket(tree, "Geometry", "NodeSocketGeometry", "OUTPUT")
    add_socket(tree, "Kaynak Rampa", "NodeSocketObject")
    add_socket(tree, "Collider Materyali", "NodeSocketMaterial",
               default=get_material(CLIP_MAT, (1.0, 0.1, 0.1, 0.4)))

    gin = node(tree, "NodeGroupInput", -500, 0)
    info = node(tree, "GeometryNodeObjectInfo", -250, 0, transform_space="RELATIVE")
    setmat = node(tree, "GeometryNodeSetMaterial", 0, 0)
    gout = node(tree, "NodeGroupOutput", 250, 0)
    link(gin.outputs["Kaynak Rampa"], info.inputs["Object"])
    link(info.outputs["Geometry"], setmat.inputs["Geometry"])
    link(gin.outputs["Collider Materyali"], setmat.inputs["Material"])
    link(setmat.outputs[0], gout.inputs["Geometry"])
    add_clip_filter(tree)
    return tree


def set_modifier_input(mod, identifier, value):
    props = getattr(mod, "properties", None)
    if props is not None and hasattr(props, "inputs"):   # Blender 5.2+
        getattr(props.inputs, identifier).value = value
    else:
        mod[identifier] = value


def find_collider(ramp):
    for obj in bpy.data.objects:
        if obj.get("cs2_source") == ramp:
            return obj
    return None


def make_collider(context, ramp):
    old = find_collider(ramp)
    if old:
        return old
    name = ramp.name + "_collider"
    # Boş bir curve objesi: geometrisini tamamen modifier üretir
    data = bpy.data.curves.new(name, "CURVE")
    col = bpy.data.objects.new(name, data)
    for collection in ramp.users_collection:
        collection.objects.link(col)
    col.parent = ramp
    col.matrix_parent_inverse = Matrix()
    col["cs2_source"] = ramp
    col.hide_select = True
    col.display_type = "WIRE"
    col.show_in_front = False
    col.hide_render = True
    tree = clip_group()
    mod = col.modifiers.new("CS2 Collider", "NODES")
    mod.node_group = tree
    identifier = next(i.identifier for i in tree.interface.items_tree
                      if i.item_type == "SOCKET" and i.name == "Kaynak Rampa")
    set_modifier_input(mod, identifier, ramp)
    col.update_tag()
    return col


def is_ramp(obj):
    return obj is not None and obj.type == "CURVE" and any(
        m.type == "NODES" and m.node_group and m.node_group.name.startswith(RAMP_PREFIX)
        for m in obj.modifiers)


# ---------------------------------------------------------------- operatörler
PATHS = (
    ("STRAIGHT", "Düz", ""),
    ("LEFT", "Sola Viraj (90°)", ""),
    ("RIGHT", "Sağa Viraj (90°)", ""),
    ("DROP", "İniş (yataydan aşağı)", ""),
    ("WAVE", "Dalga", ""),
    ("SPIRAL", "Spiral (360° iniş)", ""),
)


def path_points(kind, length):
    """(konum, teğet tutamak vektörü) listesi."""
    r, k = length, 0.5523
    if kind in {"LEFT", "RIGHT"}:
        s = -1 if kind == "LEFT" else 1
        return [((0, 0, 0), (0, r * k, 0)), ((s * r, r, 0), (s * r * k, 0, 0))]
    if kind == "DROP":
        h = length / 3
        return [((0, 0, 0), (0, length / 3, 0)), ((0, length, -h), (0, length / 3, 0))]
    if kind == "WAVE":
        step, h = length, length / 6
        return [((0, i * step, -h * (i % 2)), (0, step / 3, 0)) for i in range(4)]
    if kind == "SPIRAL":
        drop, result = length / 4, []
        for i in range(5):
            v = i * math.pi / 2
            slope = -drop / (r * math.pi / 2)
            result.append(((r - r * math.cos(v), r * math.sin(v), -drop * i),
                           (math.sin(v) * r * k, math.cos(v) * r * k, slope * r * k)))
        return result
    return [((0, 0, 0), (0, length / 3, 0)), ((0, length, 0), (0, length / 3, 0))]


class CS2SURF_OT_add(bpy.types.Operator):
    bl_idname = "curve.cs2_surf_ramp_add"
    bl_label = "CS2 Surf Rampası"
    bl_options = {"REGISTER", "UNDO"}

    path: bpy.props.EnumProperty(name="Yol", items=PATHS)
    length: bpy.props.FloatProperty(name="Uzunluk / Yarıçap", default=1024.0, min=64.0)

    def execute(self, context):
        if context.mode != "OBJECT":
            bpy.ops.object.mode_set(mode="OBJECT")
        data = bpy.data.curves.new("surf_ramp", "CURVE")
        data.dimensions = "3D"
        data.twist_mode = "Z_UP"
        points = path_points(self.path, self.length)
        spline = data.splines.new("BEZIER")
        spline.bezier_points.add(len(points) - 1)
        for point, (co, tangent) in zip(spline.bezier_points, points):
            point.co = co
            point.handle_left = [c - t for c, t in zip(co, tangent)]
            point.handle_right = [c + t for c, t in zip(co, tangent)]
            point.handle_left_type = point.handle_right_type = "ALIGNED"

        ramp = bpy.data.objects.new("surf_ramp", data)
        context.collection.objects.link(ramp)
        ramp.location = context.scene.cursor.location
        mod = ramp.modifiers.new("CS2 Surf", "NODES")
        mod.node_group = ramp_group()
        make_collider(context, ramp)

        for obj in context.selected_objects:
            obj.select_set(False)
        ramp.select_set(True)
        context.view_layer.objects.active = ramp

        # Hammer ölçeğinde çalışırken görünüm kesilmesin
        if context.screen:
            for area_ in context.screen.areas:
                if area_.type == "VIEW_3D":
                    space = area_.spaces.active
                    space.clip_end = max(space.clip_end, 200000.0)
        return {"FINISHED"}


class CS2SURF_OT_collider(bpy.types.Operator):
    bl_idname = "object.cs2_surf_collider"
    bl_label = "Collider Oluştur / Onar"
    bl_description = "Seçili rampaların eksik collider'larını oluşturur"
    bl_options = {"REGISTER", "UNDO"}

    def execute(self, context):
        ramps = [o for o in context.selected_objects if is_ramp(o)]
        clip_group()
        for ramp in ramps:
            make_collider(context, ramp)
        self.report({"INFO"}, f"{len(ramps)} rampa kontrol edildi")
        return {"FINISHED"}


def mesh_object(context, source, name, matrix, collections, depsgraph):
    mesh = bpy.data.meshes.new_from_object(
        source.evaluated_get(depsgraph), depsgraph=depsgraph)
    if not mesh.polygons:
        bpy.data.meshes.remove(mesh)
        return None
    bm = bmesh.new()
    bm.from_mesh(mesh)
    bmesh.ops.triangulate(bm, faces=bm.faces)
    bm.to_mesh(mesh)
    bm.free()
    mesh.name = name
    obj = bpy.data.objects.new(name, mesh)
    for collection in collections:
        collection.objects.link(obj)
    obj.matrix_world = matrix
    return obj


class CS2SURF_OT_bake(bpy.types.Operator):
    bl_idname = "object.cs2_surf_bake"
    bl_label = "Meshe Dönüştür (Bake)"
    bl_description = "Seçili (seçim yoksa tüm) rampaları sahnede mesh yapar"
    bl_options = {"REGISTER", "UNDO"}

    def execute(self, context):
        if context.mode != "OBJECT":
            bpy.ops.object.mode_set(mode="OBJECT")
        ramps = [o for o in context.selected_objects if is_ramp(o)]
        if not ramps:
            ramps = [o for o in context.view_layer.objects if is_ramp(o) and o.visible_get()]
        if not ramps:
            self.report({"ERROR"}, "Surf rampası bulunamadı")
            return {"CANCELLED"}
        clip = get_material(CLIP_MAT, (1.0, 0.1, 0.1, 0.4))
        baked = []
        for ramp in ramps:
            make_collider(context, ramp)
            context.view_layer.update()
            depsgraph = context.evaluated_depsgraph_get()
            live = find_collider(ramp)
            name = ramp.name
            matrix = ramp.matrix_world.copy()
            collections = list(ramp.users_collection)
            # Curve adı boşaltılır ki mesh rampanın adını alabilsin
            ramp.name = name + "_curve"
            live.name = name + "_live"

            visual = mesh_object(context, ramp, name, matrix, collections, depsgraph)
            collider = mesh_object(context, live, name + "_collider", matrix,
                                   collections, depsgraph)
            if collider:
                material = collider.data.materials
                material.clear()
                material.append(clip)
                for face in collider.data.polygons:
                    face.material_index = 0
                collider.display_type = "WIRE"
                collider.hide_render = True
            for obj in (visual, collider):
                if obj:
                    obj["cs2_curve"] = ramp
                    baked.append(obj)

            data = live.data
            bpy.data.objects.remove(live)
            bpy.data.curves.remove(data)
            ramp.select_set(False)
            ramp.hide_set(True)
            ramp.hide_render = True

        for obj in context.selected_objects:
            obj.select_set(False)
        for obj in baked:
            obj.select_set(True)
        if baked:
            context.view_layer.objects.active = baked[0]
        self.report({"INFO"}, f"{len(ramps)} rampa meshe dönüştürüldü")
        return {"FINISHED"}


class CS2SURF_OT_unbake(bpy.types.Operator):
    bl_idname = "object.cs2_surf_unbake"
    bl_label = "Curve'e Geri Dön"
    bl_description = "Seçili bake'leri siler ve curve'ü geri getirir (mesh düzenlemeleri kaybolur)"
    bl_options = {"REGISTER", "UNDO"}

    def execute(self, context):
        curves = {o.get("cs2_curve") for o in context.selected_objects} - {None}
        for curve in curves:
            name = curve.name.removesuffix("_curve")
            for obj in [o for o in bpy.data.objects if o.get("cs2_curve") == curve]:
                if obj.name in (name, name + "_collider"):
                    mesh = obj.data
                    bpy.data.objects.remove(obj)
                    bpy.data.meshes.remove(mesh)
            curve.name = name
            curve.hide_set(False)
            curve.hide_render = False
            curve.select_set(True)
            context.view_layer.objects.active = curve
            make_collider(context, curve)
        return {"FINISHED"}


class CS2SURF_PT_panel(bpy.types.Panel):
    bl_label = "CS2 Surf"
    bl_idname = "CS2SURF_PT_panel"
    bl_space_type = "VIEW_3D"
    bl_region_type = "UI"
    bl_category = "CS2 Surf"

    def draw(self, context):
        layout = self.layout
        layout.operator_menu_enum(CS2SURF_OT_add.bl_idname, "path", text="Surf Rampası Ekle")
        layout.operator(CS2SURF_OT_collider.bl_idname, icon="MOD_PHYSICS")
        layout.operator(CS2SURF_OT_bake.bl_idname, icon="MESH_DATA")
        layout.operator(CS2SURF_OT_unbake.bl_idname, icon="LOOP_BACK")
        box = layout.box()
        box.label(text="Şekil: Properties > Modifiers")
        box.label(text="Uzat: Edit Mode, uç nokta, E")
        box.label(text="Yatır (bank): Ctrl+T")


def menu_entry(self, context):
    self.layout.separator()
    self.layout.operator_menu_enum(CS2SURF_OT_add.bl_idname, "path", text="CS2 Surf Rampası")


CLASSES = (CS2SURF_OT_add, CS2SURF_OT_collider, CS2SURF_OT_bake, CS2SURF_OT_unbake, CS2SURF_PT_panel)


def register():
    for cls in CLASSES:
        bpy.utils.register_class(cls)
    bpy.types.VIEW3D_MT_curve_add.append(menu_entry)


def unregister():
    bpy.types.VIEW3D_MT_curve_add.remove(menu_entry)
    for cls in reversed(CLASSES):
        bpy.utils.unregister_class(cls)


if __name__ == "__main__":
    register()
