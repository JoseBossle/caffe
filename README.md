# CAFFE - CSS Automation For Front End

Biblioteca front-end nativa (HTML5, CSS3 e JavaScript ES6+), sem build step e sem dependências externas, projetada para estruturar interfaces web modernas com o mínimo de arquivos, cascata determinística, acessibilidade nativa e zero CSS inline.

Versão atual: 1.2.0
Demonstração ao vivo: https://josebossle.github.io/caffe/
Documentação completa: https://josebossle.github.io/caffe/docs.html
Repositório: https://github.com/JoseBossle/caffe

## 1. O Problema que a Biblioteca Resolve 

Projetos web construídos com HTML, CSS e JavaScript puros frequentemente enfrentam três gargalos:

1. Conflitos de especificidade e cascata imprevisível: folhas de estilo crescem sem hierarquia clara, levando ao uso abusivo de !important e estilos inline (style="...") difíceis de manter e incompatíveis com políticas restritivas de segurança (CSP).
2. Acoplamento excessivo a frameworks pesados: ferramentas baseadas em etapas de compilação (build steps), dezenas de pacotes transitórios ou centenas de classes utilitárias aumentam a superfície de ataque (supply chain) e o custo de manutenção em sites institucionais, landing pages, portfólios e aplicações back-end tradicionais.
3. Interatividade repetitiva e acessibilidade negligenciada: componentes comuns, como modais, menus off-canvas, abas, dropdowns, alternância de tema e carrosséis, costumam exigir scripts isolados por página, quase sempre sem focus trap, navegação por teclado ou atributos WAI-ARIA adequados.

O CAFFE resolve esse cenário entregando um núcleo enxuto, auditável e autossuficiente que automatiza layout, temas e comportamentos interativos sem sacrificar o controle do desenvolvedor.

## 2. Proposta Arquitetural

A arquitetura do CAFFE separa estrutura global, componentes interativos e identidade visual do projeto em poucos arquivos, governados por três decisões técnicas centrais.

### Camadas CSS (@layer)

A prioridade da cascata é declarada uma única vez no topo de css/core/core.css:

```css
@layer base, layout, components, utilities, theme;
