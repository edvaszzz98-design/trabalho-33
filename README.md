src/
 ├── components/
 │    ├── Sobre.jsx
 │    └── Projetos.jsx
 ├── App.jsx
 └── main.jsx
 npx create-vite@latest portfolio-react
cd portfolio-react
npm install
npm run dev
function Sobre() {
  return (
    <section>
      <h2>Sobre Mim</h2>
      <p>
        Meu nome é Edvan, tenho 23 anos e estou fazendo o curso de Desenvolvimento de Sistemas.
      </p>
    </section>
  );
}

export default Sobre;
function Projetos() {
  const projetos = [
    {
      titulo: "Portfólio Pessoal",
      descricao: "Meu site feito com HTML, CSS e JavaScript",
      link: "https://github.com/edvaszzz98-design"
    },
    {
      titulo: "Projeto de Estudos",
      descricao: "Sistema simples feito durante o curso",
      link: "https://github.com/edvaszzz98-design"
    }
  ];

  return (
    <section>
      <h2>Meus Projetos</h2>

      <div style={{ display: "flex", gap: "20px" }}>
        {projetos.map((projeto, index) => (
          <div key={index} style={{
            border: "1px solid #ccc",
            padding: "15px",
            borderRadius: "10px"
          }}>
            <h3>{projeto.titulo}</h3>
            <p>{projeto.descricao}</p>
            <a href={projeto.link} target="_blank">Ver no GitHub</a>
          </div>
        ))}
      </div>
    </section>
  );
}

export default Projetos;import Sobre from "./components/Sobre";
import Projetos from "./components/Projetos";

function App() {
  return (
    <div>
      <header>
        <h1>Edvan</h1>
      </header>

      <Sobre />
      <Projetos />

      <footer>
        <p>© 2026 - Edvan</p>
      </footer>
    </div>
  );
}

export default App;body {
  font-family: Arial;
  margin: 0;
  padding: 20px;
}

header {
  background: #222;
  color: white;
  padding: 15px;
}
