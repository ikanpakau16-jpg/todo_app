import streamlit as st
from datetime import datetime

st.set_page_config(page_title="Daftar Tugas Harian", page_icon="✅", layout="centered")

# ---------------------------------------------------------------
# Inisialisasi session state
# ---------------------------------------------------------------
if "tasks" not in st.session_state:
    st.session_state.tasks = []      # list of dict: id, title, priority, done, created
if "next_id" not in st.session_state:
    st.session_state.next_id = 1


# ---------------------------------------------------------------
# Fungsi-fungsi (callback)
# ---------------------------------------------------------------
def add_task():
    title = st.session_state.new_title.strip()
    if not title:
        st.session_state.error = "Judul tugas tidak boleh kosong."
        return
    st.session_state.error = ""
    st.session_state.tasks.append(
        {
            "id": st.session_state.next_id,
            "title": title,
            "priority": st.session_state.new_priority,
            "done": False,
            "created": datetime.now().strftime("%H:%M"),
        }
    )
    st.session_state.next_id += 1
    st.session_state.new_title = ""  # kosongkan input


def toggle_task(task_id):
    for t in st.session_state.tasks:
        if t["id"] == task_id:
            t["done"] = not t["done"]
            break


def delete_task(task_id):
    st.session_state.tasks = [t for t in st.session_state.tasks if t["id"] != task_id]


def clear_completed():
    st.session_state.tasks = [t for t in st.session_state.tasks if not t["done"]]


def clear_all():
    st.session_state.tasks = []


# ---------------------------------------------------------------
# Tampilan
# ---------------------------------------------------------------
st.title("✅ Daftar Tugas Harian")
st.caption(f"Hari ini: {datetime.now().strftime('%A, %d %B %Y')}")

# Form tambah tugas
with st.container(border=True):
    col1, col2 = st.columns([3, 1])
    col1.text_input(
        "Tugas baru",
        key="new_title",
        placeholder="Contoh: Kirim laporan mingguan",
        on_change=add_task,
    )
    col2.selectbox("Prioritas", ["Tinggi", "Sedang", "Rendah"], index=1, key="new_priority")
    st.button("➕ Tambah Tugas", on_click=add_task, use_container_width=True)
    if st.session_state.get("error"):
        st.warning(st.session_state.error)

# Statistik
total = len(st.session_state.tasks)
selesai = sum(t["done"] for t in st.session_state.tasks)
st.progress(selesai / total if total else 0.0, text=f"{selesai} dari {total} tugas selesai")

# Filter
filter_opsi = st.radio(
    "Tampilkan", ["Semua", "Belum selesai", "Selesai"], horizontal=True, label_visibility="collapsed"
)

urutan = {"Tinggi": 0, "Sedang": 1, "Rendah": 2}
tasks = sorted(st.session_state.tasks, key=lambda t: (t["done"], urutan[t["priority"]]))
if filter_opsi == "Belum selesai":
    tasks = [t for t in tasks if not t["done"]]
elif filter_opsi == "Selesai":
    tasks = [t for t in tasks if t["done"]]

ikon = {"Tinggi": "🔴", "Sedang": "🟡", "Rendah": "🟢"}

# Daftar tugas
if not tasks:
    st.info("Belum ada tugas untuk ditampilkan.")
else:
    for t in tasks:
        c1, c2, c3 = st.columns([0.08, 0.82, 0.10])
        c1.checkbox(
            "selesai",
            value=t["done"],
            key=f"chk_{t['id']}",
            on_change=toggle_task,
            args=(t["id"],),
            label_visibility="collapsed",
        )
        judul = f"~~{t['title']}~~" if t["done"] else t["title"]
        c2.markdown(f"{ikon[t['priority']]} {judul}  \n<small>dibuat {t['created']}</small>", unsafe_allow_html=True)
        c3.button("🗑️", key=f"del_{t['id']}", on_click=delete_task, args=(t["id"],), help="Hapus tugas")

# Aksi massal
if st.session_state.tasks:
    st.divider()
    a, b = st.columns(2)
    a.button("🧹 Hapus yang selesai", on_click=clear_completed, use_container_width=True)
    b.button("⚠️ Hapus semua", on_click=clear_all, use_container_width=True)

st.caption("Catatan: data tersimpan di st.session_state, sehingga akan hilang saat sesi browser ditutup atau halaman di-refresh.")
