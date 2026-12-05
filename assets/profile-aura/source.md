<!--
Na raiz do repositório, rode:
npx --yes readme-aura@1.0.20 build -s assets/profile-aura/source.md -o .readme-aura-preview.md -a assets/profile-aura
Se os nomes dos SVGs mudarem, atualize os caminhos das imagens em readme.md com os nomes gerados.
-->

```aura width=880 height=334
<div style={{ display: 'flex', width: '100%', height: '100%', position: 'relative', overflow: 'hidden', backgroundColor: '#131419', borderRadius: 12 }}>
  <img src="https://raw.githubusercontent.com/midnightshady/midnightshady/bbcf341684de414fbc8232c5090fd907f2ea97dd/assets/ascihand-removebg-preview.png" width={880} height={377} style={{ position: 'absolute', top: -22, left: 0 }} />
  <svg width="880" height="334" style={{ position: 'absolute', top: 0, left: 0 }}>
    <rect x="0.5" y="0.5" width="879" height="333" rx="11.5" fill="none" stroke="#302d38" />
  </svg>
</div>
```

```aura width=298 height=46
<div style={{ display: 'flex', position: 'relative', alignItems: 'center', justifyContent: 'center', gap: 9, width: '100%', height: '100%', borderRadius: 8, border: '1px solid #302d38', backgroundColor: '#131419', fontFamily: 'Inter' }}>
  <style>{`
    @keyframes pulse-cursor { 0%, 45% { opacity: 1; } 46%, 100% { opacity: 0.15; } }
    #terminal-cursor { animation: pulse-cursor 1.3s steps(1, end) 6; }
    @media (prefers-reduced-motion: reduce) { #terminal-cursor { animation: none; } }
  `}</style>
  <span style={{ fontSize: 16, fontWeight: 700, color: '#c6b6ee' }}>$</span>
  <span style={{ fontSize: 15, fontWeight: 600, color: '#ece7f0' }}>cd ~/DevOps_Saga</span>
  <div style={{ width: 8, height: 15 }} />
  <svg width="296" height="44" style={{ position: 'absolute', top: 0, left: 0 }}>
    <rect id="terminal-cursor" x="229" y="15" width="8" height="15" rx="1" fill="#c6b6ee" />
  </svg>
</div>
```
