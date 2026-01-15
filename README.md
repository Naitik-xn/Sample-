from flask import Flask, render_template, request, redirect, url_for, flash
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager, UserMixin, login_user, login_required, logout_user, current_user
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__)
app.config['SECRET_KEY'] = 'your_secret_key_here'  # Change in production
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///anime_shop.db'  # In-memory for demo; use real DB later
db = SQLAlchemy(app)
login_manager = LoginManager(app)
login_manager.login_view = 'login'

# User model
class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(150), unique=True, nullable=False)
    password = db.Column(db.String(150), nullable=False)

# Product model
class Product(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(150), nullable=False)
    description = db.Column(db.Text, nullable=False)
    price = db.Column(db.Float, nullable=False)
    category = db.Column(db.String(50), nullable=False)  # e.g., 'Ninja Gear', 'Magical Artifacts'

# Cart model (simple; in production, use sessions or a proper cart system)
class Cart(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'), nullable=False)
    product_id = db.Column(db.Integer, db.ForeignKey('product.id'), nullable=False)
    quantity = db.Column(db.Integer, default=1)

@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

# Initialize DB and add sample data
with app.app_context():
    db.create_all()
    if not Product.query.first():
        products = [
            Product(name="Ninja Kunai Set", description="Sharp blades for stealthy anime adventures!", price=29.99, category="Ninja Gear"),
            Product(name="Magical Wand", description="Channel your inner sorceress with this enchanted wand.", price=49.99, category="Magical Artifacts"),
            Product(name="Chibi Plushie", description="Cute plushie of your favorite anime character.", price=19.99, category="Collectibles"),
        ]
        db.session.add_all(products)
        db.session.commit()

@app.route('/')
def index():
    products = Product.query.all()
    return render_template('index.html', products=products)

@app.route('/register', methods=['GET', 'POST'])
def register():
    if request.method == 'POST':
        username = request.form['username']
        password = generate_password_hash(request.form['password'])
        user = User(username=username, password=password)
        db.session.add(user)
        db.session.commit()
        flash('Registration successful! Please log in.', 'success')
        return redirect(url_for('login'))
    return render_template('register.html')

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        user = User.query.filter_by(username=username).first()
        if user and check_password_hash(user.password, password):
            login_user(user)
            return redirect(url_for('index'))
        flash('Invalid credentials.', 'danger')
    return render_template('login.html')

@app.route('/logout')
@login_required
def logout():
    logout_user()
    return redirect(url_for('index'))

@app.route('/add_to_cart/<int:product_id>')
@login_required
def add_to_cart(product_id):
    cart_item = Cart(user_id=current_user.id, product_id=product_id)
    db.session.add(cart_item)
    db.session.commit()
    flash('Added to cart!', 'success')
    return redirect(url_for('index'))

@app.route('/cart')
@login_required
def cart():
    cart_items = Cart.query.filter_by(user_id=current_user.id).all()
    products = [Product.query.get(item.product_id) for item in cart_items]
    total = sum(p.price for p in products)
    return render_template('cart.html', products=products, total=total)

@app.route('/checkout')
@login_required
def checkout():
    # Simulate checkout; in real app, integrate payment
    Cart.query.filter_by(user_id=current_user.id).delete()
    db.session.commit()
    flash('Purchase complete! (Simulated)', 'success')
    return redirect(url_for('index'))

if __name__ == '__main__':
    app.run(debug=True)
