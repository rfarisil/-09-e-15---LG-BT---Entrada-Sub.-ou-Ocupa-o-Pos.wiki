![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)

## 1.2	– Escolher Serviço

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":9*

## 1.3 Deseja Realizar Orçamento Estimado?	 

*Após selecionar o tipo de atividade, terá um radio buton para escolher entre os tipos de orçamentos. Caso o projetista escolha Orçamento Estimado, será redirecionado a outro site [A DEFINIR]*

*Caso o projetista escolha Orçamento Conexão, seguirá para a etapa 1.4*

## 1.4 Escolher Entre Ligação Nova ou Conexão

*Nesta etapa será necessário consultar o cep e número no endpoint (/api/instalação/endereço/{cep}/{numero}):*

![image](https://user-images.githubusercontent.com/124386955/229893350-32edf533-4e84-480e-91a2-fff160beb254.png)

*Logo após iremos verificar o endpoint (/api/instalacao/medidor/{medidor})*
####FALTA PRINT####
 *Também o número prévio da atividade da atividade no endpoint (/api/criarprojeto/consultardadosprojetoprevio?numeroAtividadeProjetoPrevio={numeroAtividadeProjetoPrevio}):* 

![image](https://user-images.githubusercontent.com/124386955/229893593-59ccdbd0-3ef8-4b7a-b8ff-a4f7d57601f8.png)




## 1.5 Necessária Aprovação Prévia de Projeto?

*Nesta etapa de aprovação prévia de projeto, após passar pelo cadastro reduzido e anexos, será iniciado um protocolo, número de atividade e nota de serviço.*

## 1.6 Informar Dados da Instalação

*É necessário informar os dados de instalação para montagem do json que iremos criar o projeto*

## 1.7 Informar Dados do Cliente

*Iremos informar os dados do cliente, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*

![image](https://user-images.githubusercontent.com/124386955/229894287-b55200fa-87de-4938-881c-594eece44bb0.png)

*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

![image](https://user-images.githubusercontent.com/124386955/229894366-22350011-44d1-473b-888a-43e7b2224354.png)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://user-images.githubusercontent.com/124386955/229894449-4c6b9794-3f2b-4c85-bff8-3c93eab65eca.png)

*Posteriormente iremos verificar o cep no endpoint (api/internal/getendereco/{cep})*

![image](https://user-images.githubusercontent.com/124386955/229894534-36e2c834-3095-40fa-b9de-5433cf8a4377.png)

## 1.9 Informar a Categoria Existente

*Necessário informar categoria existente para complemento do json*

## 1.10 Informar Dados de Geração

*Necessário informar dados de geração para complemento do json*

## 1.11 Calcular Categoria da Potência do Gerador

*Será calculado a categoria da potência do gerador  para adicionar ao json*

## 1.12 Calcular Carga Projetada ou Utilizar a Categoria Existente

*Será calculado a carga projeto projeto ou utilizado a que existe para adicionar o ao json*

## 1.13 Calcular Categoria Resultante e Informar a Categoria Selecionada

*Será calculado a categoria resultante e informado a categoria  para adicionar o ao json*

## 1.14 Informar Dados das Beneficiárias

*Necessário informar os dados do beneficiário para complemento do json*

## 1.15 Confirmar Envio do Pedido

*Nesse momento será apresentado a tela para confirmação do pedido que irá realizar posts nos endpoints: (/api/criarProjeto/validarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/229895789-aaab8115-8543-4e6d-89cf-07328e195c33.png)

*Depois iremos bater no endpoint (/api/criarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/229895911-aa819aba-c073-4328-9790-c7ef64113005.png)


## 1.16 Anexar Arquivos 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*

![image](https://user-images.githubusercontent.com/124386955/229896677-87668411-d15a-4198-aacb-624452211255.png)

![image](https://user-images.githubusercontent.com/124386955/229896709-35903381-5b23-4fe1-9a93-471482e1bcd4.png)

![image](https://user-images.githubusercontent.com/124386955/229896731-db180c83-35ff-4852-8fae-7d6e11708e0f.png)

![image](https://user-images.githubusercontent.com/124386955/229896746-446f52d0-a99a-483e-b60f-e65ca902dec6.png)

![image](https://user-images.githubusercontent.com/124386955/229896771-497ca189-5914-406b-80f2-ae717d7fdb46.png)

![image](https://user-images.githubusercontent.com/124386955/229896797-3d6ca30a-6427-491e-a201-d16f305502ee.png)

![image](https://user-images.githubusercontent.com/124386955/229896821-7a0916a4-57b9-4a50-9974-3fbaa272fc32.png)

![image](https://user-images.githubusercontent.com/124386955/229896850-b110e50e-28cc-4cf8-a0b5-b45a8f3c091c.png)

![image](https://user-images.githubusercontent.com/124386955/229896890-77300ef9-d864-44d2-9bf1-b926e020b328.png)

*Após os anexos serem adicionados, devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={codigoProjeto})*

![image](https://user-images.githubusercontent.com/124386955/229896949-f98844e0-2fe5-4397-b0dd-7c448634df8b.png)




### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
  "cd_Classificacao": 9,
  "cd_Classe": 1,
  "id_Subclasse": 1,
  "id_Finalidade_Uso": 1, 
  "dt_Ligacao_Prevista": "2023-06-30",  
  "ds_Titulo": "TESTE PROJETO 9",
  "cd_Tensao_Fornecimento": 1296,
  "Cd_Tipo_Fornecimento": 1,
  "email_Profissional_Responsavel": "teste@teste.com",
  "vl_carga_total_projetada": 50,
  "respostasPerguntasCriacaoProjeto": {
    "edificioQuadroPosteMaisUmMedidor": "Não",
    "ramalEntradaSubterraneo": "Não",
    "medicaoFixadaPosteDistribuidora": "Não"
  },
  "enderecoInstalacao": {
    "cd_Segmento": 5,
    "cd_Logradouro": 2020831,
    "cd_Bairro": 145521,
    "cd_Municipio": 3520509,
    "nr_Cep": "13348380",
    "nm_Logradouro": "R ANTONIO CANTELLI",
    "nm_Bairro": "JD MORADA DO SOL",
    "nr_Imovel": "616",
    "cd_Tipo_complemento": "BL",
    "cd_Tipo_complemento_2": "AP",
    "ds_Complemento": "A",
    "ds_Complemento_2": "210",
    "ds_Referencia": "Em frente ao posto de gasolina",
    "ds_Localizacao": "URBANA"
  },
  "cliente": {
    "tipoPessoa": 2,
    "NomeCliente": "José",
    "SobrenomeCliente": "Silva",
    "DataNascimento": "11/06/2000",
    "Cpf": "04315353370",
    "telefone": "(19)3130-0833",
    "celular": "(19)99140-0808",
    "email": "karina.barrufi@pdg.com.br"
  },
  "enderecoCliente": {
    "cd_Segmento": 5,
    "cd_Logradouro": 2020831,
    "cd_Bairro": 145521,
    "cd_Municipio": 3520509,
    "nr_Cep": "13348380",
    "nm_Logradouro": "R ANTONIO CANTELLI",
    "nm_Bairro": "JD MORADA DO SOL",
    "nr_Imovel": "616",
    "cd_Tipo_complemento": "BL",
    "cd_Tipo_complemento_2": "AP",
    "ds_Complemento": "A",
    "ds_Complemento_2": "210",
    "ds_Referencia": "Em frente ao posto de gasolina",
    "ds_Localizacao": "URBANA"
  },  
  "enderecoCorrespondencia": {
    "eIgualEnderecoInstalacao": true
  },
  "contatoComercial": {
    "nome": "ANDRÉ",
    "sobrenome": "MUNIZ",
    "email": "andremuniz@gmail.com",
    "cpf": "210.497.288-40",
    "telefone": "(19) 3945-3652",
    "celular": "(19) 99352-4367"
  },
  "projetoInformacoesAdicionais": {
    "latitude": "-22.85692",
    "longitude": "-47.04598",
    "Cd_Categoria_Existente": 1,
    "Cd_Categoria_Cadastrada": 1,
    "Cd_Categoria_Escolhida": 1,
    "nr_Atividade_Analise_Previa": "109876354",
    "fg_Ligacao": true,
    "fg_Mudanca_Posicao_Ponto_Entrega": true,
    "fg_Extensao_Complementacao_Rede_Distribuicao": true,
    "inscricaoEstadual": "445068647110",
    "carga_atual": "44",
    "fg_Autoriza_Entrega_Documento_Custo_Obra": true
  }
}


```

</p>
</details>







🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F09%20e%2015%20%2D%20Liga%C3%A7%C3%A3o%20Nova%20Baixa%20Tens%C3%A3o%20%E2%80%93%20Entrada%20Subterr%C3%A2nea%20ou%20Ocupa%C3%A7%C3%A3o%20de%20Poste&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)