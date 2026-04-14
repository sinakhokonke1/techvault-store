# techvault-store
Full-stack e-commerce platform for premium electronics
# Create backend
cd backend

# package.json
cat > package.json << 'EOF'
{
  "name": "techvault-backend",
  "version": "1.0.0",
  "description": "TechVault E-Commerce Backend",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "dotenv": "^16.0.3",
    "stripe": "^12.0.0"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}
EOF

# .env file
cat > .env << 'EOF'
STRIPE_SECRET_KEY=sk_test_YOUR_SECRET_KEY_HERE
STRIPE_PUBLIC_KEY=pk_test_YOUR_PUBLIC_KEY_HERE
PORT=5000
NODE_ENV=development
EOF

# server.js
cat > server.js << 'EOF'
const express = require('express');
const cors = require('cors');
const dotenv = require('dotenv');
const stripe = require('stripe');

dotenv.config();

const app = express();
const stripeClient = stripe(process.env.STRIPE_SECRET_KEY);

// Middleware
app.use(cors());
app.use(express.json());

// In-memory database
let products = [
  {
    id: 1,
    name: 'iPhone 16 Series',
    price: 999,
    image: '/images/iphone-16.jpg',
    description: 'Latest iPhone with A18 chip',
    stock: 5,
    category: 'iphones'
  },
  {
    id: 2,
    name: 'iPhone 13 Pro Max',
    price: 799,
    image: '/images/iphone-13.jpg',
    description: '128GB · Sierra Blue · 100% Battery',
    stock: 3,
    category: 'iphones'
  },
  {
    id: 3,
    name: 'PS5 Ghost of Yōtei',
    price: 599,
    image: '/images/ps5.jpg',
    description: 'Limited Edition PS5 with DualSense',
    stock: 2,
    category: 'consoles'
  }
];

let orders = [];

// Products API
app.get('/api/products', (req, res) => {
  res.json(products);
});

app.get('/api/products/:id', (req, res) => {
  const product = products.find(p => p.id === parseInt(req.params.id));
  if (!product) return res.status(404).json({ error: 'Product not found' });
  res.json(product);
});

app.post('/api/products', (req, res) => {
  const { name, price, image, description, stock, category } = req.body;
  const newProduct = {
    id: Math.max(...products.map(p => p.id), 0) + 1,
    name, price, image, description, stock, category
  };
  products.push(newProduct);
  res.status(201).json(newProduct);
});

// Cart validation
app.post('/api/cart/validate', (req, res) => {
  const { items } = req.body;
  const issues = [];
  items.forEach(item => {
    const product = products.find(p => p.id === item.id);
    if (!product) {
      issues.push(`Product ${item.id} not found`);
    } else if (product.stock < item.quantity) {
      issues.push(`${product.name} only has ${product.stock} in stock`);
    }
  });
  res.json({ valid: issues.length === 0, issues });
});

// Orders API
app.post('/api/orders', (req, res) => {
  const { items, customer, total } = req.body;
  const orderId = `ORD-${Date.now()}`;
  const order = { id: orderId, items, customer, total, status: 'pending', created_at: new Date() };
  orders.push(order);
  res.status(201).json(order);
});

app.get('/api/orders/:id', (req, res) => {
  const order = orders.find(o => o.id === req.params.id);
  if (!order) return res.status(404).json({ error: 'Order not found' });
  res.json(order);
});

// Payment API
app.post('/api/payment/intent', async (req, res) => {
  try {
    const { amount, email, description } = req.body;
    const intent = await stripeClient.paymentIntents.create({
      amount: Math.round(amount * 100),
      currency: 'usd',
      metadata: { email, description }
    });
    res.json({ clientSecret: intent.client_secret });
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// Health check
app.get('/api/health', (req, res) => {
  res.json({ status: 'Server running' });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`🚀 TechVault API running on http://localhost:${PORT}`);
});
EOF

cd ..
