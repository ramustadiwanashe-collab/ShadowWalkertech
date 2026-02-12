# ShadowWalkertech
Creating better future 
from flask import Flask, request, redirect, session
from flask_sqlalchemy import SQLAlchemy
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__)
app.secret_key = "shadowwalker_secret"

app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///users.db"
app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False
db = SQLAlchemy(app)

# ---------------- DATABASE ----------------
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(100), unique=True, nullable=False)
    password = db.Column(db.String(200), nullable=False)

class Note(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    content = db.Column(db.Text, nullable=False)
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'))

with app.app_context():
    db.create_all()

# ---------------- LAYOUT TEMPLATE ----------------
def layout(content):
    if "user" not in session:
        return redirect("/login")

    return f"""
    <html>
    <head>
    <style>
        body {{
            margin: 0;
            font-family: Arial;
            background-color: #90ee90;
        }}

        .container {{
            display: flex;
            height: 100vh;
        }}

        .sidebar {{
            width: 250px;
            background: black;
            padding-top: 30px;
            color: #00ff00;
        }}

        .sidebar a {{
            display: block;
            padding: 20px;
            text-decoration: none;
            color: #00ff00;
            font-size: 18px;
            font-weight: bold;
            transition: 0.3s;
        }}

        .sidebar a:hover {{
            background: #00ff00;
            color: black;
        }}

        /* CONTENT CENTERED */
        .content {{
            flex: 1;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
        }}

        .center-box {{
            width: 600px;
        }}

        h1 {{
            font-size: 40px;
            margin-bottom: 30px;
        }}

        .card {{
            background: black;
            color: #00ff00;
            padding: 25px;
            margin: 20px 0;
            border-radius: 15px;
            font-size: 22px;
        }}

        textarea {{
            width: 100%;
            padding: 15px;
            font-size: 18px;
            border-radius: 10px;
            border: none;
            margin-top: 15px;
        }}

        button {{
            padding: 15px 25px;
            font-size: 18px;
            margin-top: 15px;
            border-radius: 10px;
            border: none;
            background: #00aa00;
            color: white;
            cursor: pointer;
        }}

        button:hover {{
            background: #00ff00;
            color: black;
        }}

        .note {{
            background: #111;
            padding: 15px;
            margin-top: 15px;
            border-radius: 10px;
        }}

        .delete {{
            color: red;
            font-size: 14px;
            display: block;
            margin-top: 5px;
        }}
    </style>
    </head>

    <body>
        <div class="container">

            <div class="sidebar">
                <a href="/dashboard">🏠 Home</a>
                <a href="/ai">🤖 AI Topics</a>
                <a href="/cyber">🔐 Cyber Security</a>
                <a href="/hacking">💻 Hacking Hub</a>
                <a href="/notes">📘 Notes</a>
                <a href="/profile">👤 Profile</a>
                <a href="/logout">🚪 Logout</a>
            </div>

            <div class="content">
                <div class="center-box">
                    {content}
                </div>
            </div>

        </div>
    </body>
    </html>
    """

# ---------------- AUTH ----------------
@app.route("/")
def home():
    if "user" in session:
        return redirect("/dashboard")
    return redirect("/login")

@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        username = request.form["username"]
        password = generate_password_hash(request.form["password"])
        if User.query.filter_by(username=username).first():
            return "User already exists"
        db.session.add(User(username=username, password=password))
        db.session.commit()
        return redirect("/login")

    return """
    <h2>Register</h2>
    <form method="POST">
        <input name="username" placeholder="Username" required><br><br>
        <input type="password" name="password" placeholder="Password" required><br><br>
        <button type="submit">Register</button>
    </form>
    <a href="/login">Login</a>
    """

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        user = User.query.filter_by(username=request.form["username"]).first()
        if user and check_password_hash(user.password, request.form["password"]):
            session["user"] = user.username
            return redirect("/dashboard")
        return "Invalid credentials"

    return """
    <h2>Login</h2>
    <form method="POST">
        <input name="username" placeholder="Username" required><br><br>
        <input type="password" name="password" placeholder="Password" required><br><br>
        <button type="submit">Login</button>
    </form>
    <a href="/register">Create Account</a>
    """

# ---------------- DASHBOARD (CENTERED) ----------------
@app.route("/dashboard")
def dashboard():
    content = f"""
        <h1>Welcome {session['user']} 🔥</h1>

        <div class="card">ShadowWalkerTech Admin Panel</div>
        <div class="card">Total Sections: 6</div>
        <div class="card">System Status: Online ✅</div>
    """
    return layout(content)

# ---------------- OTHER PAGES ----------------
@app.route("/ai")
def ai():
    return layout("""
        <h1>🤖 AI Topics</h1>
        <div class="card">Machine Learning</div>
        <div class="card">Neural Networks</div>
        <div class="card">Automation Systems</div>
        <div class="card">AI Security</div>
    """)

@app.route("/cyber")
def cyber():
    return layout("""
        <h1>🔐 Cyber Security</h1>
        <div class="card">Network Security</div>
        <div class="card">Encryption</div>
        <div class="card">Firewalls</div>
        <div class="card">Penetration Testing Basics</div>
    """)

@app.route("/hacking")
def hacking():
    return layout("""
        <h1>💻 Ethical Hacking Hub</h1>
        <div class="card">Kali Linux Tools</div>
        <div class="card">Nmap</div>
        <div class="card">Wireshark</div>
        <div class="card">Metasploit (Education Only)</div>
    """)

@app.route("/notes", methods=["GET", "POST"])
def notes():
    user = User.query.filter_by(username=session["user"]).first()

    if request.method == "POST":
        db.session.add(Note(content=request.form["note"], user_id=user.id))
        db.session.commit()

    notes = Note.query.filter_by(user_id=user.id).all()

    notes_html = ""
    for note in notes:
        notes_html += f"""
        <div class="note">
            {note.content}
            <a class="delete" href="/delete/{note.id}">Delete</a>
        </div>
        """

    return layout(f"""
        <h1>📘 Notes</h1>
        <form method="POST">
            <textarea name="note" rows="4" required></textarea>
            <button type="submit">Add Note</button>
        </form>
        {notes_html}
    """)

@app.route("/delete/<int:id>")
def delete(id):
    note = Note.query.get(id)
    db.session.delete(note)
    db.session.commit()
    return redirect("/notes")

@app.route("/profile")
def profile():
    user = User.query.filter_by(username=session["user"]).first()
    note_count = Note.query.filter_by(user_id=user.id).count()

    return layout(f"""
        <h1>👤 Profile</h1>
        <div class="card">Username: {user.username}</div>
        <div class="card">User ID: {user.id}</div>
        <div class="card">Total Notes: {note_count}</div>
    """)

@app.route("/logout")
def logout():
    session.pop("user", None)
    return redirect("/login")

# ---------------- RUN ----------------
if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000, debug=True)
