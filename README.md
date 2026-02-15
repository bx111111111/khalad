# على جهازك (Termux)
mkdir shop
cd shop

# الملفات الثلاثة
cat > package.json << 'EOF'
{
  "name": "simple-shop",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
EOF

cat > server.js << 'EOF'
const express = require("express");
const fs = require("fs");
const app = express();

app.use(express.json());
app.use(express.static("public"));

const file = "products.json";

if (!fs.existsSync(file)) {
  fs.writeFileSync(file, JSON.stringify([]));
}

app.get("/products", (req, res) => {
  const products = JSON.parse(fs.readFileSync(file));
  res.json(products);
});

app.post("/add-product", (req, res) => {
  const products = JSON.parse(fs.readFileSync(file));
  products.push(req.body);
  fs.writeFileSync(file, JSON.stringify(products, null, 2));
  res.send({ status: "ok", product: req.body });
});

const PORT = process.env.PORT || 10000;
app.listen(PORT, '0.0.0.0', () => {
  console.log(`Server running on port ${PORT}`);
});
EOF

echo '[]' > products.json
mkdir public
# (ملف HTML الطويل حطيته قبل شوي)
