# 🧭 Pathfinding Visualizer - Interactive Algorithm Simulation & Learning Lab

[![React 19](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-Animations-0055FF?style=for-the-badge&logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![Algorithms](https://img.shields.io/badge/Algorithms-6_Core_Solvers-orange?style=for-the-badge)](https://en.wikipedia.org/wiki/Pathfinding)
[![Portfolio](https://img.shields.io/badge/Portfolio-yucelgumus.dev-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://www.yucelgumus.dev/)

> 2 boyutlu interaktif bir ızgara (grid) üzerinde bilgisayar bilimlerinin en temel **6 yol bulma algoritmasını (A*, Dijkstra, BFS, DFS, Greedy Best-First, Çift Yönlü Arama)** adım adım görselleştiren, ağırlıklı düğümler (weight nodes) ve engel duvarları çizmeye imkan tanıyan eğitici algoritma simülatörü.

---

## 🌟 Öne Çıkan Özellikler

- 🧠 **6 Farklı Yol Bulma Algoritması Desteği:**
  1. **A\* Search (A-Star):** Manhattan/Öklid sezgiseli (heuristic) ile en kısa yolu garantileyen en popüler algoritma.
  2. **Dijkstra:** Ağırlıklı graflarda başlangıçtan hedefe mutlak en kısa yolu bulan klasik algoritma.
  3. **BFS (Breadth-First Search):** Ağırlıksız graflarda en kısa yolu bulan genişlik öncelikli arama.
  4. **DFS (Depth-First Search):** Derinlik öncelikli labirent keşfi algoritması.
  5. **Greedy Best-First Search:** Sadece sezgisel mesafeye göre en hızlı hedefe odaklanan arama.
  6. **Bidirectional Search:** Başlangıç ve bitişten aynı anda birbirine doğru ilerleyen çift yönlü arama.
- 🎨 **İnteraktif Grid & Çizim Araçları:** Fareyle sürükleyerek duvarlar (duvar engelleri), ağırlık noktaları ekleme, başlangıç ve bitiş noktalarını taşıyabilme (`useGridInteraction.js`).
- ⚡ **Framer Motion & Pürüzsüz Dalga Animasyonları:** Ziyaret edilen düğümlerin (visited nodes) ve bulunan en kısa yolun (shortest path) kademeli animasyonu (`usePathAnimation.js`).
- 📊 **Gerçek Zamanlı İstatistik Paneli:** Ziyaret edilen toplam düğüm sayısı, bulunan yolun uzunluğu ve algoritma çalışma süresi (ms) (`StatsBar.js`).
- 💡 **Etkileşimli Rehber & Eğitim Modalı:** Her algoritmanın zaman/alan karmaşıklığını ($O(V + E)$) açıklayan bilgilendirici kılavuz.

---

## 🏗️ Mimari & Algoritma Motoru

```mermaid
graph TD
    GridState[(Grid Düğüm Matrisi)] --> Solver{Algoritma Seçimi}
    Solver -->|A* / Greedy| Heuristic[Manhattan Sezgiseli + MinPriorityQueue]
    Solver -->|Dijkstra| MinHeap[Min Priority Queue]
    Solver -->|BFS / DFS| QueueStack[Queue & Stack Yapıları]
    Solver -->|Bidirectional| DualFrontier[Çift Yönlü Sınır Taraması]
    Heuristic --> AnimationHook[usePathAnimation: Adım Adım Render]
    MinHeap --> AnimationHook
    QueueStack --> AnimationHook
    DualFrontier --> AnimationHook
    AnimationHook --> Stats[StatsBar: Düğüm Sayısı & Süre]
```

---

## 🚀 Hızlı Başlangıç

### Gereksinimler
- **Node.js**: v16.0 veya üstü

### Kurulum

```bash
git clone https://github.com/yucel-gumus/path_find.git
cd path_find

npm install
```

### Başlatma

```bash
npm start
```

Tarayıcınızda `http://localhost:3000` adresinde açılacaktır.

---

## 📂 Proje Dizin Yapısı

```
path_find/
├── package.json
├── tailwind.config.js
├── postcss.config.js
└── src/
    ├── App.js
    ├── AlgorithmSimulator.js       # Simülatör ana görünümü
    ├── algorithms/                 # Algoritma implementasyonları
    │   ├── astar.js
    │   ├── dijkstra.js
    │   ├── bfs.js
    │   ├── dfs.js
    │   ├── greedy.js
    │   └── bidirectional.js
    ├── components/
    │   ├── Grid.js                 # 2D Izgara bileşeni
    │   ├── Cell.js                 # Tekil ızgara hücresi
    │   ├── ControlPanel.js         # Algoritma seçici ve başlatma butonları
    │   ├── StatsBar.js             # Performans ve düğüm istatistikleri
    │   └── TutorialModal.js        # Eğitici rehber diyaloğu
    ├── hooks/
    │   ├── useGridInteraction.js   # Duvar çizme ve taşıma kancası
    │   └── usePathAnimation.js     # Animasyon zamanlayıcı
    └── data/
        ├── minPriorityQueue.js     # Öncelikli kuyruk veri yapısı
        └── gridHelpers.js          # Koordinat ve komşu bulma fonksiyonları
```

---

## 📄 Lisans
Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.

---

## 👨‍💻 Geliştirici & İletişim

**Yücel Gümüş** - Full Stack Developer

- 🌐 **Web Sitesi / Portfolyo:** [yucelgumus.dev](https://www.yucelgumus.dev/)
- 💼 **LinkedIn:** [linkedin.com/in/yucel-gumus](https://www.linkedin.com/in/yucel-gumus/)
- 🐙 **GitHub:** [@yucel-gumus](https://github.com/yucel-gumus)

<p align="left">
  <a href="https://www.yucelgumus.dev/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Developed%20by-Yücel%20Gümüş-blue?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Yücel Gümüş Portfolio" />
  </a>
</p>
