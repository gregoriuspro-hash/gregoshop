# RPG Digital Shop – Full

## Jalankan
```
npm install
npm run dev
```

## Troubleshooting instalasi macet di "Installing packages"
- Pastikan Node.js >= 18: `node -v`
- Reset cache: `npm cache clean --force`
- Hapus `node_modules` & `package-lock.json`, lalu `npm install`
- Ganti registry default: `npm config set registry https://registry.npmjs.org/`
- Jika Windows/antivirus memblokir, jalankan terminal **as Administrator**
- Jika error dependency, coba: `npm install --legacy-peer-deps`
