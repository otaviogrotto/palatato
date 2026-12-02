# Palatato | ODS 3: Saúde e Bem-Estar

## 📖 Sobre o Projeto
O **Palatato** é uma aplicação web desenvolvida como proposta de intervenção tecnológica para o **Objetivo de Desenvolvimento Sustentável (ODS) 3 da ONU**. O sistema realiza o cálculo do metabolismo basal e do gasto calórico diário, fornecendo sugestões qualitativas de refeições saudáveis de acordo com o objetivo do usuário (emagrecimento, manutenção ou ganho de massa). 

O foco é democratizar a informação nutricional básica e auxiliar na prevenção de doenças crônicas não transmissíveis através da educação alimentar.

## ⚙️ Funcionalidades
- Coleta de dados antropométricos (peso, altura, idade, sexo e nível de atividade).
- Cálculo automático da Taxa de Metabolismo Basal (TMB) via fórmula de Harris-Benedict.
- Projeção do Gasto Energético Total (GET).
- Exibição de cardápios qualitativos baseados no objetivo selecionado.
- Interface responsiva (Mobile-first).

## 🎨 Paleta de Cores

A paleta foi pensada para transmitir confiança, saúde e naturalidade — valores diretamente ligados ao tema de alimentação saudável e bem-estar.

| Nome              | Hex       | Papel                                              |
|-------------------|-----------|----------------------------------------------------|
| Verde musgo       | `#3d7a4f` | Cor primária — identidade visual principal         |
| Verde escuro      | `#2b5737` | Hover, contrastes, cabeçalho de destaque e rodapé  |
| Verde suave       | `#e8f5ec` | Fundo de seções de destaque e cartões              |
| Terracota escuro  | `#a65822` | Cor secundária — badges da ODS 3 e avisos          |
| Terracota suave   | `#fdf0e6` | Fundo de avisos e blocos de atenção                |
| Off-white         | `#f9f7f4` | Fundo geral da página                              |
| Branco            | `#ffffff` | Superfície de cartões, formulários e texto em destaque |
| Preto suave       | `#1e1e1e` | Texto principal                                    |
| Cinza médio       | `#555555` | Texto secundário e rótulos de formulário           |
| Borda suave       | `#ddd5cc` | Bordas de cartões e separadores                    |

### Justificativa

O **verde musgo** (`#3d7a4f`) foi escolhido como cor principal por sua associação cultural imediata com natureza, saúde e frescor — elementos coerentes com uma ferramenta de orientação alimentar. É uma tonalidade com saturação controlada, o que evita o cansaço visual em sessões de leitura e preenchimento de dados.

O **terracota escuro** (`#a65822`) entra como cor de apoio para criar contraste quente: enquanto o verde remete ao vegetal e ao saudável, o terracota evoca o grão, a terra e o alimento natural. Juntos, formam uma identidade visual que foge do estereótipo clínico e frio do branco-azul, tornando o ambiente mais acolhedor.

Em relação ao **público-alvo** — pessoas de diferentes faixas etárias que buscam orientação nutricional básica, gratuita e acessível, muitas vezes sem familiaridade com termos técnicos de saúde —, a paleta foi pensada para transmitir **clareza, confiança e acessibilidade**. O fundo **off-white** (`#f9f7f4`) substitui o branco puro para reduzir a fadiga visual em telas, mantendo luminosidade sem o excesso de brilho e facilitando a leitura em dispositivos móveis ou desktops.

Do ponto de vista de **legibilidade e contraste**, a combinação de texto escuro (`#1e1e1e`) sobre fundos claros (`#f9f7f4`, `#e8f5ec` ou `#ffffff`) garante razões de contraste acima de 14:1, em conformidade com o nível AAA das diretrizes WCAG. O verde escuro (`#2b5737`) e o verde musgo (`#3d7a4f`) sobre branco atingem 8,33:1 e 5,13:1, respectivamente, e o texto branco (`#ffffff`) sobre o terracota escuro (`#a65822`) nos badges da ODS 3 atinge 5,20:1 — superando a razão mínima AA (4,5:1) em todos os contextos de uso.

## 🚀 Tecnologias Utilizadas
- **HTML5:** Estruturação semântica das páginas.
- **CSS3:** Estilização, layout em Flexbox/Grid e responsividade.

## 📂 Estrutura do Projeto
```
palatato/
├── assets/
│   └── css/
│       └── style.css         # Estilos globais e de componentes
├── index.html                # Página inicial com a calculadora
├── resultados.html           # Tela de exibição dos cálculos e dietas
└── sobre.html                # Informações sobre o projeto e a ODS 3
```

## 🛠️ Como executar
1. Faça o clone deste repositório:
   `git clone https://github.com/otaviogrotto/palatato.git`
2. Acesse a pasta do projeto.
3. Abra o arquivo `index.html` em qualquer navegador web de sua preferência.
*(Nenhuma instalação de dependências ou servidor local é estritamente necessária para rodar a aplicação base).*

## ⚠️ Aviso Legal
Esta é uma ferramenta acadêmica de triagem e conscientização. Os resultados gerados **não substituem** a consulta com um profissional de Nutrição habilitado. 

## 👨‍💻 Autor
Desenvolvido por **Otávio Augusto Grotto Silva** para a disciplina de Introdução ao Desenvolvimento Web - UFFS Campus Chapecó/SC.
