## Introduction

AI model assets are meant to represent exchangeable AI Models for both, distributed AI
learning techniques and existing AI Models. Therefore, AI Model Asset reflects a number of
aspects of AI models which will be exploited by search and discovery mechanisms to retrieve
relevant offerings for Consumers. 

## Properties

The following properties have been identified to become part
of this class:

| Property        | Namespace | Domain       | Range             | Description                                                                                                                                   |
| --------------- | --------- | ------------ | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| identifier      | sedimark  | AiModelAsset | xsd:string        | Identifier of the Model Asset                                                                                                                 |
| description     | sedimark  | AiModelAsset | xsd:string        | Overview description of the Model Asset                                                                                                       |
| category        | sedimark  | AiModelAsset | xsd:string        | Type of machine learning algorithms, i.e. Supervised Learning, Unsupervised Learning, Semi-supervised learning, Reinforcement Learning        |
| purpose         | sedimark  | AiModelAsset | xsd:string        | General purpose of the Model e.g. Classification, Natural Language Understanding, Recommendation, Forecasting, Synthetic Data Generation etc. |
| algorithm       | sedimark  | AiModelAsset | xsd:string        | The algorithm used for the model, e.g. Neural Network,                                                                                        |
| serialization   | sedimark  | AiModelAsset | xsd:string        | The model serving serialisation format; e.g. tensorflow, parquet, pytorch etc.                                                                |
| version         | sedimark  | AiModelAsset | xsd:string        | The version of the Model. This is particulary important for decentralised learning                                                            |
| execution       | sedimark  | AiModelAsset | xsd:string        | How the model will be deployed (parallel execution of the algorithms) (centralised, federated etc,)                                           |
| size            | sedimark  | AiModelAsset | xsd:float         | memory size of the model in Gigabytes                                                                                                         |
| modified        | sedimark  | AiModelAsset | xsd:DateTimeStamp | when the model was last modified                                                                                                              |
| handleStream    | sedimark  | AIModelAsset | xsd:boolean       | whether the model adapted to work with streams.                                                                                               |
| inputFormat     | sedimark  | AIModelAsset | xsd:string        | Accepted input format for the model                                                                                                           |
| inputParameters | sedimark  | AIModelAsset | xsd:string        | Parameters passed to the model (Stringified array)                                                                                            |
| format          | sedimark  | Input/Output | xsd:string        | The structure of the data; i.e. PandasDataFrame                                                                                               |
| type            | sedimark  | Architecture | xsd:string        |                                                                                                                                               |
|                 |           |              |                   |                                                                                                                                               |

![image](https://github.com/user-attachments/assets/4e126ebd-841b-466c-90f3-d9f173973591)
