1. install virtual environment (lingkungan virtual agar modul2 tidak tumpang tindih dengan modul lain): 'python3 -m venv env', kemudian klik enter
    nama virtual environment yang telah dibuat sebelumnya adalah env
2. untuk mengaktifkan virtual environment adalah dengan menjalankan perintah  'env/Scripts/activate' di terminal
    Disini yang ada 3 modul yang dibutuhkan yaitu
    - flask : framework yang akan kita gunakan
    - sass : untuk tampilan web
    - sqlAlchemy : untuk database
3. Untuk menginstall itu semua, jalankan perintah 'pip3 install Flask Flask-Scss Flask-SQLAlchemy'
    Pip list digunakan untuk mengetahui apa saja modul yang sudah diinstall
4. Membuat file Requirements.txt dengan 'pip freeze > requirements.txt
    Mari membuat flask yang paling sederhana yaitu dengan menampilkan hello world
5. Buat file 'app.py' isi dengan kode berikut
``` 
    from flask import Flask
    from flask_scss import Scss
    from flask_sqlalchemy import SQLAlchemy
```
Saas atau Scss dapat didapatkan juga melalui menu extentions di visual studio code dan ketikan saas pada kolom pencarian 

6. lanjutkan dengan isi dari file app.py:
```
    # my app
    app = Flask(__name__)

    @app.route('/')
    def index():
        return'Testing 123'

    if __name__ in '__main__':
        app.run(debug=True)
```
ketika user mengunjungi index(ini seperti beranda) disini saya hanya menulis / maka web akan menampilkan 'Testing 123' dan dibawahnya ada debugger
 untuk  menjalankannya ketik 'flask run' kemudian buka web browser, ketikkan 'localhost:5000', dan web browser akan menampilkan 'Testing 123'
Flask digunakan seperti hub yaitu manajer untuk semua rute ke semua halaman yang berbeda

7. Buat folder dengan nama templates, folder ini akan menampung setiap halaman web individual di situs web
8. Buat folder bernama static, dan static akan menampung file css atau JavaScript
9. Buat file index.html di dalam folder templates untuk sedikit mewarnai halaman index, isi dengan kode berikut:
```
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>My App</title>
        <link rel="stylesheet" href="static/style.css">
    </head>
    <body>
        <h1>Welcome to my App</h1>
        <p>
            Lorem ipsum dolor sit amet, consectetur adipisicing elit. Commodi ratione at fugit sequi tempora sapiente, assumenda, culpa cupiditate dicta deserunt nesciunt qui quia eveniet quae architecto voluptatum rem maiores explicabo.
        </p>
    </body>
    </html>
```
10. Kembali ke file app.py pada baris from flask import Flask tambahkan render_template, dan isi dari fungsi index() diganti menjadi render_template(index.html). sehingga kode di app.py menjadi:
```
    from flask import Flask, render_template
    from flask_scss import Scss
    from flask_sqlalchemy import SQLAlchemy

    # my app
    app = Flask(__name__)


    @app.route('/')
    def index():
        return render_template('index.html')

    if __name__ in '__main__':
        app.run(debug=True)
```

11. Untuk menggunakan saas dari vscode, caranya bisa klik watch saas di bagian bawah terminal
12. Buat file styles.css di dalam folder static, kemudian isi dengan kode berikut:
```
    body{
        background-color: wheat;
    }
```
14. Untuk menautkan file css dan file html menggunakan jinja maka pada link yang tadinya di file index.html adalah
```
    <link rel="stylesheet" href="static/style.css">
    menjadi 
    <link rel="stylesheet" href="{{url_for('static', filename='styles.css')}}">
```
16. kembali ke file index.html, ubah isi dari bagian body menjadi
```
    <body>
        <div class="content">
            <h1>Task Smash 2.0</h1>
            <table>
                <tr>
                    <th>Task</th>
                    <th>Added</th>
                    <th>Actions</th>
                </tr>
                <tr>
                    <td>Content</td>
                    <td>Date</td>
                    <td>More</td>
                </tr>
            </table>
            <form action="">
                <input type="text" name="content" if='' content>
                <input type="submit" value="Add Task" id="btn_add">
            </form>
        </div>
    </body>
```
16. Disini akan dibuat seperti inheritance jinja dengan menggunakan {%%}
17. Buat file base.html di folder templates, kemudian buat struktur file html dengan menulis ! kemudian tekan tab, jangan lupa tautkan file cssnya seperti yang sudah ditulis di atas menggunakan tanda {}. di bawah kode tautan tuliskan kode inheritance jinja sebagai berikut
```
    {% block head %}
    {% endblock %}
kemudian di bagian body juga sama, ketikan kode untuk inheritance sbb;
    {% block body %}
    {% endblock % }
```
19. Kemudian untuk mewariskan kode yang sudah ada di file base.html ke index.html cukup copy paste kode
```
    {% extends 'base.html' %}
    
    {% block head %}
    {% endblock %}

    dan juga

    {% block body %}

    <!-- kode lain yang diinginkan bisa dituliskan dalam bagian ini  -->

    {% endblock % }
```
21. Pergi ke file app.py tambahkan kode
```
    ....
    app = Flask(__name__)
    Scss(app)
    ...
```
23. Melakukan konfigurasi SQLAlchemy, pergi ke file app.py
```
    ...
    Scss(app)
    app.config['SQLALCHEMY_DATABASE_URI'] = "sqlite:///database.db" <!-- nama database bisa di sesuaikan -->
    db = SQLAlchemy(app)
```
25. Selanjutnya adalah membuat model
```
    ...
    db = SQLAlchemy(app)

    class MyClass(db.Model):
        id = db.Column(db.Integer, primary_key=True)
        content = db.Column(db.String(100), nullable=False)
        complete = db.Column(db.Integer, default=0)
        created = db.Column(db.DateTime, default=datetime.utcnow)

        def __repr__(self):
            return f'Task {self.id}'

```
19. Tmabahkan juga kode berikut pada file yang sama 
```
    ....
    if __name__ == '__main__':
        with app.app_context():
            db.create_all()

        app.run(debug=True)
```
Seluruh kode dalam poin 19 ini mempunyai maksud : 'kalau file ini dijalankan langsung, maka buat tabel-tabel database, lalu jalankan server Flask dengan mode debug'

20. code Route ke home page menjadi seperti ini
```
@app.route('/', methods=['POST','GET'])
def index():
    # add a task
    if request.method == 'POST':
        current_task = request.form['content']
        new_task = MyTask(content = current_task)
        try:
            db.session.add(new_task)
            db.session.commit()
            return redirect('/')
        except Exception as e:
            print(f'ERROR:{e}')
            return f'ERROR:{e}'
        
    # see all current task
    else:
        tasks = MyTask.query.order_by(MyTask.created).all()
        return render_template('index.html', tasks=tasks)

```
22. file: templates/index.html class content
```
<!-- Sebelum  -->
        <div class="content">
            <h1>Task Smash 2.0</h1>
            <table>
                <tr>
                    <th>Task</th>
                    <th>Added</th>
                    <th>Actions</th>
                </tr>
                <tr>
                    <td>Content</td>
                    <td>Date</td>
                    <td>More</td>
                </tr>
            </table>
            <form action="">
                <input type="text" name="content" if='' content>
                <input type="submit" value="Add Task" id="btn_add">
            </form>
        </div>

        <!-- Sesudah -->
        <div class="content">
            <h1>Task Smash 2.0</h1>


            {% if tasks i length < 1%}
            <h3>There are no task ... Create one here!</h3>
            {% else %}

            <table>
                <tr>
                    <th>Task</th>
                    <th>Added</th>
                    <th>Actions</th>
                </tr>
                {% for task in tasks  %}
                <tr>
                    <td>{{task.content}}</td>
                    <td>{{task.created.strftime(''%Y-%m-%d %H:%M')}}</td>
                    <td>
                        <a href="/delete/{{task.id}}">Delete</a>
                        <br>
                        <a href="/update/{{task.id}}">Edit</a>
                        
                    </td>
                </tr>
                {% endfor %}
            </table>
            {% endif %}
            <form action="">
                <input type="text" name="content" if='' content>
                <input type="submit" value="Add Task" id="btn_add">
            </form>
        </div>
```
22. file app.py
Menambahkan fitur delete
```
    @app.route('/delete/<int:id>')
    def delete(id:int):
        delete_task = MyTask.query.get_or_404(id)
        try:
            db.session.delete(delete_task)
            db.session.commit()
            return redirect('/')
        except Exception as e : 
            return f'ERROR:{e}'
```

24. file app.py
Menambahkan fitur edit
```
    @app.route('/edit/<int:id>', methods=['GET', 'POST'])
    def edit(id:int):
        task = MyTask.query.get_or_404(id)
        if request.method == 'POST':
            task.content = request.form['content']
            try:
                db.session.commit()
                return redirect('/')
            except Exception as e : 
                return f'ERROR:{e}'
        else:
            return render_template('edit.html',task=task)
```
26. Buat file edit.html di folder templates
isi dengan code :
```
    {% extends 'base.html' %}

    <!-- This is head content -->
    {% block head%}
    <title>Task Smask</title>
    {% endblock %}

    <!-- This is body content -->
    {% block body %}

    <div class="content">
        <h1>Update Task</h1>

        <form action="/edit/{{task.id}}" method="POST">
            <input type="text" name="content" id="content" value="{{task.content}}">
            <input type="submit" value="Update">
        </form>
    </div>
```
26. Gunakan Saas untuk mempercantik halaman website
27. Untuk mendeploy aplikasi, pergi ke file app.py ubah kode 
```
    ....
    if __name__ == '__main__':
        with app.app_context():
            db.create_all()

        app.run(debug=True)
```
menjadi 
```
    ...
    if __name__ == '__main__':
    app.run(debug=True)
```
kemudian lakukan perubahan juga pada SQLAlchemy
```
    ...
    app.config['SQLALCHEMY_DATABASE_URI'] = "sqlite:///database.db"
    <!-- tambahkan kode ini  -->
    app.config['SQLALCHEMY_TRACK_MODIFICATION'] = False
    <!--  -->
    db = SQLAlchemy(app)
```
Terkahir pada class MyTask, tamabahkan juga code 
```
    class MyTask(db.Model):
        .....
    
    with app.app_context():
        db.create_all()
```
28. Upload folder proyek ini ke github dengan cara
 - install git pada folder proyek : git init
 - tambahkan semua file ke git : git add .
 - commit perubahan : git commit -m "First commit - Flask To Do List App"
 - Masuk ke akun github, buat repository dengan klik tombol new repository
 - beri nama, misalnya flask-todolist
 - pilih public atau private
 - click create repository
28. Gunakan pythonanywhere untuk mendeploy aplikasi, buka situs [pyt](https://www.pythonanywhere.com/) dan buat akun pada website tersebut
28. Pilih menu web pada navbar
29. Klik add a new web app, kemudian setelah muncul tampilan baru disebelah tombol tersebut klik next
30. Pilih Manual Configuration
31. Pilih versi python, lalu klik next
32. Pergi ke menu console di navbar
33. Klik Bash
34. Di dalam bash tersebut buat sebuah virtual environment dengan menjalankan kode : mkvirtualenv myvirtualenv --python=/usr/bin/python3.10


















