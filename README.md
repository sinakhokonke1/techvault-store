# techvault-store
Full-stack e-commerce platform for premium electronics
# Clone the repo
git clone https://github.com/sinakhokonke1/techvault-store.git
cd techvault-store

# Create folder structure
mkdir backend frontend

# Create .gitignore
cat > .gitignore << 'EOF'
node_modules/
.env
.env.local
.DS_Store
*.log
dist/
build/
.vscode/
EOF

git add .gitignore
git commit -m "Add gitignore"
