"""
ExpTrack - AI/ML Experiment Tracker
Course   : Advanced Programming (Final Project)
Student  : Eman Shehzadi
Roll No  : 241984
Tools    : Python, tkinter (GUI), sqlite3 (Database)

Default login  ->  User ID: Eman    Password: 241984
"""

import csv
import hashlib
import sqlite3
import tkinter as tk
from datetime import datetime
from tkinter import ttk, messagebox, filedialog

DB_NAME = "exptrack.db"

MODEL_TYPES = ["CNN", "RNN", "LSTM", "Transformer", "Random Forest",
               "SVM", "Linear Regression", "Logistic Regression", "Other"]
FRAMEWORKS = ["PyTorch", "TensorFlow", "Keras", "Scikit-learn", "Other"]
STATUS_LIST = ["Completed", "Running", "Failed"]

# ---------------------------------------------------------------------
#  DATABASE LAYER  (sqlite3  -  CRUD: Create, Read, Update, Delete)
# ---------------------------------------------------------------------


def hash_password(password):
    """Store passwords as a SHA-256 hash, never as plain text."""
    return hashlib.sha256(password.encode("utf-8")).hexdigest()


class Database:
    def __init__(self, path=DB_NAME):
        self.path = path
        self.create_tables()

    def _run(self, sql, params=(), fetch=False):
        """Open connection -> execute -> commit -> close (as in lectures)."""
        dbcon = sqlite3.connect(self.path)
        try:
            cur = dbcon.cursor()
            cur.execute(sql, params)
            rows = cur.fetchall() if fetch else None
            dbcon.commit()                      # commit = save
            return rows
        except sqlite3.Error:
            dbcon.rollback()                    # rollback = go back
            raise
        finally:
            dbcon.close()

    def create_tables(self):
        self._run("""CREATE TABLE IF NOT EXISTS users(
                        username TEXT PRIMARY KEY,
                        password TEXT NOT NULL)""")
        self._run("""CREATE TABLE IF NOT EXISTS experiments(
                        exp_id     INTEGER PRIMARY KEY,
                        name       TEXT    NOT NULL,
                        model_type TEXT    NOT NULL,
                        dataset    TEXT    NOT NULL,
                        framework  TEXT    NOT NULL,
                        lr         REAL    NOT NULL CHECK(lr > 0),
                        batch_size INTEGER NOT NULL CHECK(batch_size > 0),
                        epochs     INTEGER NOT NULL CHECK(epochs > 0),
                        accuracy   REAL    CHECK(accuracy BETWEEN 0 AND 100),
                        loss       REAL    CHECK(loss >= 0),
                        status     TEXT    NOT NULL,
                        notes      TEXT,
                        created_at TEXT    NOT NULL)""")
        # default user so the login form works on first run
        self._run("INSERT OR IGNORE INTO users(username, password) VALUES (?, ?)",
                  ("Eman", hash_password("241984")))

    # ---------- users ----------
    def check_login(self, username, password):
        rows = self._run("SELECT 1 FROM users WHERE username=? AND password=?",
                         (username, hash_password(password)), fetch=True)
        return len(rows) > 0

    # ---------- CREATE ----------
    def add(self, rec):
        """rec = (exp_id or None, name, model, dataset, framework, lr,
                  batch, epochs, accuracy, loss, status, notes)"""
        now = datetime.now().strftime("%Y-%m-%d %H:%M")
        self._run("""INSERT INTO experiments(exp_id, name, model_type, dataset,
                     framework, lr, batch_size, epochs, accuracy, loss, status,
                     notes, created_at)
                     VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?)""", rec + (now,))

    # ---------- READ ----------
    def get_all(self):
        return self._run("""SELECT exp_id, name, model_type, dataset, framework,
                            lr, batch_size, epochs, accuracy, loss, status,
                            created_at FROM experiments ORDER BY exp_id""",
                         fetch=True)

    def get_one(self, exp_id):
        rows = self._run("SELECT * FROM experiments WHERE exp_id=?",
                         (exp_id,), fetch=True)
        return rows[0] if rows else None

    def search(self, keyword):
        like = "%" + keyword + "%"
        return self._run("""SELECT exp_id, name, model_type, dataset, framework,
                            lr, batch_size, epochs, accuracy, loss, status,
                            created_at FROM experiments
                            WHERE name LIKE ? OR dataset LIKE ?
                               OR model_type LIKE ? OR framework LIKE ?
                            ORDER BY exp_id""",
                         (like, like, like, like), fetch=True)

    # ---------- UPDATE ----------
    def update(self, exp_id, rec):
        """rec = (name, model, dataset, framework, lr, batch, epochs,
                  accuracy, loss, status, notes)"""
        self._run("""UPDATE experiments SET name=?, model_type=?, dataset=?,
                     framework=?, lr=?, batch_size=?, epochs=?, accuracy=?,
                     loss=?, status=?, notes=? WHERE exp_id=?""",
                  rec + (exp_id,))

    # ---------- DELETE ----------
    def delete(self, exp_id):
        self._run("DELETE FROM experiments WHERE exp_id=?", (exp_id,))

    # ---------- summary ----------
    def stats(self):
        total = self._run("SELECT COUNT(*) FROM experiments", fetch=True)[0][0]
        done = self._run("SELECT COUNT(*) FROM experiments WHERE status='Completed'",
                         fetch=True)[0][0]
        avg = self._run("""SELECT AVG(accuracy) FROM experiments
                           WHERE accuracy IS NOT NULL""", fetch=True)[0][0]
        best = self._run("""SELECT name, accuracy FROM experiments
                            WHERE accuracy IS NOT NULL
                            ORDER BY accuracy DESC LIMIT 1""", fetch=True)
        return total, done, avg, (best[0] if best else None)


# ---------------------------------------------------------------------
#  GUI LAYER  (tkinter)
# ---------------------------------------------------------------------
BG_DARK = "#1e1e2e"
BG_FRAME = "#313244"
FG_TEXT = "#cdd6f4"
ACCENT = "#89b4fa"


class ExpTrackApp:
    def __init__(self):
        self.db = Database()
        self.root = tk.Tk()                       # Create canvas / form
        self.root.title("ExpTrack - User Login")
        self.root.geometry("600x400")
        self.root.configure(bg="black")
        self.show_login()
        self.root.mainloop()                      # Complete show

    # ================= LOGIN SCREEN =================
    def show_login(self):
        self.root.geometry("600x400")
        self.root.title("ExpTrack - User Login")
        self.root.configure(bg="black")

        label1 = tk.Label(self.root, text="ExpTrack Login", bg="red", fg="white",
                          font=("Calibri", 16, "bold"))
        label1.pack(pady=10)

        frame1 = tk.Frame(self.root, bd=2, bg="pink", width=200)
        frame1.pack(pady=10)
        frame2 = tk.Frame(self.root, bd=2, bg="#d8bfd8", width=200)
        frame2.pack(pady=10)

        tk.Label(frame1, text="User ID:", bg="red", fg="white").grid(
            row=0, column=0, padx=5, pady=5)
        tk.Label(frame1, text="Password:", bg="red", fg="white").grid(
            row=1, column=0, padx=5, pady=5)

        self.entry_user = tk.Entry(frame1, width=30)
        self.entry_user.grid(row=0, column=1, padx=5, pady=5)
        self.entry_pwd = tk.Entry(frame1, width=30, show="*")
        self.entry_pwd.grid(row=1, column=1, padx=5, pady=5)

        btn_login = tk.Button(frame2, text="Login", width=15,
                              command=self.login_check)
        btn_login.grid(row=0, column=0, padx=5, pady=5)
        btn_clear = tk.Button(frame2, text="Clear", width=15,
                              command=self.clear_login)
        btn_clear.grid(row=0, column=1, padx=5, pady=5)

        self.entry_user.focus()
        self.root.bind("<Return>", lambda e: self.login_check())

    def login_check(self):
        user = self.entry_user.get().strip()
        pwd = self.entry_pwd.get()
        if user == "" or pwd == "":
            messagebox.showinfo("Error", "Fields can't be empty")
        elif self.db.check_login(user, pwd):
            messagebox.showinfo("Info", "Welcome " + user)
            self.root.unbind("<Return>")
            self.show_main()
        else:
            messagebox.showerror("Error", "Invalid User ID or Password")

    def clear_login(self):
        self.entry_user.delete(0, tk.END)
        self.entry_pwd.delete(0, tk.END)
        self.entry_user.focus()

    # ================= MAIN SCREEN =================
    def show_main(self):
        for w in self.root.winfo_children():      # remove the login widgets
            w.destroy()
        self.root.title("ExpTrack - AI/ML Experiment Tracker")
        self.root.geometry("1180x700")
        self.root.configure(bg=BG_DARK)

        tk.Label(self.root, text="ExpTrack  |  AI/ML Experiment Tracker",
                 bg=ACCENT, fg="black", font=("Calibri", 18, "bold")
                 ).pack(fill="x")

        # ---------- Frame 1 : form ----------
        form = tk.LabelFrame(self.root, text=" Experiment Details ", bg=BG_FRAME,
                             fg=FG_TEXT, font=("Calibri", 11, "bold"), bd=2)
        form.pack(fill="x", padx=10, pady=8)

        def lbl(text, r, c):
            tk.Label(form, text=text, bg=BG_FRAME, fg=FG_TEXT,
                     font=("Calibri", 11)).grid(row=r, column=c, sticky="w",
                                                padx=8, pady=4)

        lbl("Exp ID:", 0, 0)
        self.ent_id = tk.Entry(form, width=22)
        self.ent_id.grid(row=0, column=1, padx=5, pady=4)
        lbl("Name:", 0, 2)
        self.ent_name = tk.Entry(form, width=28)
        self.ent_name.grid(row=0, column=3, padx=5, pady=4)

        lbl("Model Type:", 1, 0)
        self.cmb_model = ttk.Combobox(form, values=MODEL_TYPES, width=19,
                                      state="readonly")
        self.cmb_model.grid(row=1, column=1, padx=5, pady=4)
        lbl("Dataset:", 1, 2)
        self.ent_dataset = tk.Entry(form, width=28)
        self.ent_dataset.grid(row=1, column=3, padx=5, pady=4)

        lbl("Framework:", 2, 0)
        self.cmb_fw = ttk.Combobox(form, values=FRAMEWORKS, width=19,
                                   state="readonly")
        self.cmb_fw.grid(row=2, column=1, padx=5, pady=4)
        lbl("Epochs:", 2, 2)
        self.ent_epochs = tk.Entry(form, width=28)
        self.ent_epochs.grid(row=2, column=3, padx=5, pady=4)

        lbl("Learning Rate:", 3, 0)
        self.ent_lr = tk.Entry(form, width=22)
        self.ent_lr.grid(row=3, column=1, padx=5, pady=4)
        lbl("Batch Size:", 3, 2)
        self.ent_batch = tk.Entry(form, width=28)
        self.ent_batch.grid(row=3, column=3, padx=5, pady=4)

        lbl("Accuracy (%):", 4, 0)
        self.ent_acc = tk.Entry(form, width=22)
        self.ent_acc.grid(row=4, column=1, padx=5, pady=4)
        lbl("Loss:", 4, 2)
        self.ent_loss = tk.Entry(form, width=28)
        self.ent_loss.grid(row=4, column=3, padx=5, pady=4)

        lbl("Status:", 5, 0)
        self.var_status = tk.StringVar(value="Completed")
        rb = tk.Frame(form, bg=BG_FRAME)
        rb.grid(row=5, column=1, columnspan=3, sticky="w")
        for s in STATUS_LIST:
            tk.Radiobutton(rb, text=s, value=s, variable=self.var_status,
                           bg=BG_FRAME, fg=FG_TEXT, selectcolor=BG_DARK,
                           activebackground=BG_FRAME,
                           activeforeground=FG_TEXT).pack(side="left", padx=4)
        lbl("Notes:", 6, 0)
        self.ent_notes = tk.Entry(form, width=62)
        self.ent_notes.grid(row=6, column=1, columnspan=3, sticky="w",
                            padx=5, pady=4)

        # ---------- Frame 2 : buttons ----------
        bar = tk.Frame(self.root, bg=BG_FRAME, bd=2)
        bar.pack(fill="x", padx=10, pady=4)
        buttons = [("Add", self.add_record), ("Update", self.update_record),
                   ("Delete", self.delete_record), ("Search", self.search_record),
                   ("Clear", self.clear_form), ("Show All", self.load_table),
                   ("Export CSV", self.export_csv), ("Demo Data", self.demo_data),
                   ("Logout", self.logout)]
        for i, (text, cmd) in enumerate(buttons):
            tk.Button(bar, text=text, width=12, command=cmd).grid(
                row=0, column=i, padx=5, pady=6)

        # ---------- Frame 3 : table ----------
        tbl = tk.Frame(self.root, bg=BG_DARK)
        tbl.pack(fill="both", expand=True, padx=10, pady=4)
        cols = ("ID", "Name", "Model", "Dataset", "Framework", "LR", "Batch",
                "Epochs", "Acc %", "Loss", "Status", "Created")
        widths = (45, 160, 100, 110, 90, 70, 55, 55, 60, 60, 80, 120)
        self.tree = ttk.Treeview(tbl, columns=cols, show="headings", height=10)
        for c, w in zip(cols, widths):
            self.tree.heading(c, text=c)
            self.tree.column(c, width=w, anchor="center")
        sb = ttk.Scrollbar(tbl, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=sb.set)
        self.tree.pack(side="left", fill="both", expand=True)
        sb.pack(side="right", fill="y")
        self.tree.bind("<<TreeviewSelect>>", self.on_select)

        # ---------- Summary bar ----------
        self.lbl_stats = tk.Label(self.root, text="", bg=BG_DARK, fg=ACCENT,
                                  font=("Calibri", 11, "bold"))
        self.lbl_stats.pack(fill="x", pady=6)

        self.load_table()

    # ---------- helpers ----------
    def read_form(self, need_id=False):
        """Validate the form. Returns a dict or None (after showing a message)."""
        try:
            name = self.ent_name.get().strip()
            dataset = self.ent_dataset.get().strip()
            model = self.cmb_model.get()
            fw = self.cmb_fw.get()
            if not name or not dataset or not model or not fw:
                messagebox.showinfo("Error", "Name, Model, Dataset and "
                                             "Framework are required")
                return None

            exp_id = None
            if self.ent_id.get().strip():
                exp_id = int(self.ent_id.get())
            elif need_id:
                messagebox.showinfo("Error", "Enter Exp ID")
                return None

            lr = float(self.ent_lr.get())
            batch = int(self.ent_batch.get())
            epochs = int(self.ent_epochs.get())
            acc = float(self.ent_acc.get()) if self.ent_acc.get().strip() else None
            loss = float(self.ent_loss.get()) if self.ent_loss.get().strip() else None
        except ValueError:
            messagebox.showerror("Error", "Learning rate, batch size, epochs, "
                                          "accuracy and loss must be numbers")
            return None

        if lr <= 0 or batch <= 0 or epochs <= 0:
            messagebox.showerror("Error", "LR, Batch size and Epochs must be > 0")
            return None
        if acc is not None and not (0 <= acc <= 100):
            messagebox.showerror("Error", "Accuracy must be between 0 and 100")
            return None
        if loss is not None and loss < 0:
            messagebox.showerror("Error", "Loss cannot be negative")
            return None
        return dict(id=exp_id, name=name, model=model, dataset=dataset, fw=fw,
                    lr=lr, batch=batch, epochs=epochs, acc=acc, loss=loss,
                    status=self.var_status.get(),
                    notes=self.ent_notes.get().strip())

    def load_table(self, rows=None):
        if rows is None:
            rows = self.db.get_all()
        for item in self.tree.get_children():
            self.tree.delete(item)
        for r in rows:
            self.tree.insert("", "end", values=r)
        self.refresh_stats()

    def refresh_stats(self):
        total, done, avg, best = self.db.stats()
        avg_txt = "-" if avg is None else "%.2f%%" % avg
        best_txt = "-" if best is None else "%s (%.2f%%)" % (best[0], best[1])
        self.lbl_stats.config(text="Total: %d   |   Completed: %d   |   "
                                   "Average Accuracy: %s   |   Best Run: %s"
                                   % (total, done, avg_txt, best_txt))

    def fill_form(self, rec):
        """rec is a full row of the experiments table."""
        self.clear_form()
        self.ent_id.insert(0, rec[0])
        self.ent_name.insert(0, rec[1])
        self.cmb_model.set(rec[2])
        self.ent_dataset.insert(0, rec[3])
        self.cmb_fw.set(rec[4])
        self.ent_lr.insert(0, rec[5])
        self.ent_batch.insert(0, rec[6])
        self.ent_epochs.insert(0, rec[7])
        if rec[8] is not None:
            self.ent_acc.insert(0, rec[8])
        if rec[9] is not None:
            self.ent_loss.insert(0, rec[9])
        self.var_status.set(rec[10])
        self.ent_notes.insert(0, rec[11] or "")

    def on_select(self, event):
        sel = self.tree.selection()
        if sel:
            exp_id = self.tree.item(sel[0])["values"][0]
            rec = self.db.get_one(exp_id)
            if rec:
                self.fill_form(rec)

    # ---------- button commands ----------
    def add_record(self):
        d = self.read_form()
        if d is None:
            return
        try:
            self.db.add((d["id"], d["name"], d["model"], d["dataset"], d["fw"],
                         d["lr"], d["batch"], d["epochs"], d["acc"], d["loss"],
                         d["status"], d["notes"]))
        except sqlite3.IntegrityError:
            messagebox.showerror("Error", "This Exp ID already exists")
            return
        messagebox.showinfo("Info", "Experiment added successfully")
        self.clear_form()
        self.load_table()

    def update_record(self):
        d = self.read_form(need_id=True)
        if d is None:
            return
        if self.db.get_one(d["id"]) is None:
            messagebox.showinfo("Error", "No experiment with this ID")
            return
        self.db.update(d["id"], (d["name"], d["model"], d["dataset"], d["fw"],
                                 d["lr"], d["batch"], d["epochs"], d["acc"],
                                 d["loss"], d["status"], d["notes"]))
        messagebox.showinfo("Info", "Experiment updated")
        self.load_table()

    def delete_record(self):
        txt = self.ent_id.get().strip()
        if not txt.isdigit():
            messagebox.showinfo("Error", "Enter or select a valid Exp ID")
            return
        exp_id = int(txt)
        if self.db.get_one(exp_id) is None:
            messagebox.showinfo("Error", "No experiment with this ID")
            return
        if messagebox.askyesno("Confirm", "Delete experiment %d?" % exp_id):
            self.db.delete(exp_id)
            self.clear_form()
            self.load_table()

    def search_record(self):
        """Search by Exp ID if given, otherwise by keyword in Name field."""
        id_txt = self.ent_id.get().strip()
        if id_txt:
            if not id_txt.isdigit():
                messagebox.showerror("Error", "Exp ID must be a number")
                return
            rec = self.db.get_one(int(id_txt))
            if rec is None:
                messagebox.showinfo("Result", "No record found")
                return
            self.fill_form(rec)
            self.load_table([rec[:11] + (rec[12],)])
            return
        key = self.ent_name.get().strip() or self.ent_dataset.get().strip()
        if not key:
            messagebox.showinfo("Error", "Enter Exp ID, Name or Dataset to search!")
            return
        rows = self.db.search(key)
        if not rows:
            messagebox.show
