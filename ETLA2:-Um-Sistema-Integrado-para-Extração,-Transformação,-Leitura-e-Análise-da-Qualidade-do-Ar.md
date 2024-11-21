**Analisado por Beatriz Macedo**  

De acordo com os autores, baseados nos trabalhos de Ostermayer; Heck (2003) e Arbex et al. (2012), um dos maiores problemas enfrentados pela humanidade é a poluição do ar, que além de causar o efeito estufa, também afeta a saúde e a qualidade de vida da população. No entanto, esse problema poderia ser mitigado com um sistema de monitoramento da qualidade do ar em diferentes pontos da cidade, permitindo o desenvolvimento de soluções mais assertivas.  

O artigo trata do sistema integrado ETLA2, utilizado para extração, transformação, leitura e análise da qualidade do ar. Inicialmente, o protótipo do ETLA2 foi desenvolvido na plataforma Arduino, com o objetivo de coletar informações sobre umidade, temperatura e gases, conforme apresentado por Groth (2017). O artigo detalha a evolução do sistema, que agora inclui novas funcionalidades, melhora na coleta de dados e na interface do sistema de controle, oferecendo acessos diferenciados para administradores e usuários. Além disso, o ETLA2 passou a medir com alto detalhamento a concentração de monóxido de carbono (CO), principal causador de problemas de saúde, e dióxido de carbono (CO₂), o maior responsável pelas mudanças climáticas.  

## Pesquisas Relacionadas  

Os autores revisaram estudos que exploram os impactos da poluição do ar na saúde e no ambiente:  

1. **Gouveia et al. (2003):** Mostra como o ar das cidades de São Paulo e Rio de Janeiro afeta a saúde da população, correlacionando concentrações de poluentes com hospitalizações por problemas cardiorrespiratórios e mortalidade.  
2. **Arbex et al. (2012):** Relata que partículas e gases poluentes em áreas urbanas e rurais causam várias doenças, analisando concentrações de poluentes em um intervalo de 250 anos.  
3. **Del Pino et al. (2018):** Relaciona o avanço da tecnologia ao aumento do consumo de energia, cuja produção (majoritariamente por queima de combustíveis fósseis) é um dos principais contaminantes do ar, solo e água.  
4. **Braga et al. (2001):** Compara o aumento de veículos em circulação em São Paulo com a piora na qualidade de vida da população, destacando a poluição como o principal causador de doenças.  

O ETLA2 se destaca por ser um sistema automatizado que permite à população verificar a qualidade do ar local, utilizando parâmetros definidos pelo Governo Brasileiro, ONU e relatórios do IPCC (Painel Intergovernamental sobre Mudança do Clima).  

## Testes do Sistema  

Os testes foram realizados em 2018 na cidade de Frederico Westphalen - RS, no campus da Universidade Federal de Santa Maria e na estação do centro da cidade.  

### Tecnologias Utilizadas  

- **Template AdminLTE:** Código aberto, personalizável e compatível com diferentes navegadores.  
- **API do Google Maps:** Para informações geográficas e mapas (projetos sem fins comerciais).  
- **ACL Defender (Laravel):** Controle de acessos para administradores e usuários.  
- **Highcharts (JavaScript):** Geração de gráficos dinâmicos.  
- **Banco de Dados PostgreSQL:** Para armazenamento de dados.  
- **Plataforma Arduino:** Processa entradas e saídas entre dispositivos e sensores.  
- **Sensores:**  
  - DHT22: Mede temperatura e umidade do ar.  
  - MQ-135: Mede concentrações de CO e CO₂.  

O sistema apresenta dados em tempo real para as localidades monitoradas. Administradores podem cadastrar novos locais, enquanto usuários têm acesso apenas à visualização dos dados.  

## Pontos Fortes  

- **Acessibilidade:** Sistema web permite acesso via navegadores, sem necessidade de instalação de softwares adicionais.  
- **Simplicidade:** Interface intuitiva e responsiva.  
- **Baixo Custo:** Implementação acessível e com dados adequados para qualificação ambiental.  

## Limitações e Melhorias  

Atualmente, o sistema monitora apenas temperatura, umidade, CO e CO₂. Sugestões de melhorias incluem:  
- Adicionar monitoramento de outros gases.  
- Oferecer mais opções de unidades de medida.  
- Desenvolver um aplicativo para acesso via smartphones.  
- Incluir baterias reservas em estações para garantir funcionamento contínuo.  

Esses aspectos mostram que, apesar de robusto e econômico, o ETLA2 possui potencial para aprimoramentos, especialmente em termos de expansão de funcionalidades e autonomia operacional.  

---

## Referências Bibliográficas  

PERLIN, Rodrigo; BREZOLIN, Uelinton Quatrin; CANDATEN, Luciano; BERTOLINI, Cristiano; SILVA, Joel da; SILVEIRA, Sidnei Renato. *ETLA2: um sistema integrado para extração, transformação, leitura e análise da qualidade do ar.* Revista Eletrônica de Sistemas de Informação e Gestão Tecnológica, Vol. 10, Nro. 2, 2019.
