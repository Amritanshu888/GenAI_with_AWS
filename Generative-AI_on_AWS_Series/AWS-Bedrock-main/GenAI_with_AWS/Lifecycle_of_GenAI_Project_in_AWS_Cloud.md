# **Generative AI Project Lifecycle – Detailed Lecture Notes**

Topic: Generative AI on Cloud | Based entirely on the provided lecture transcript

## **1. Introduction to the Generative AI Project Lifecycle**

The **Generative AI Project Lifecycle** is a sequence of steps followed when developing and deploying Generative AI applications in cloud environments.

The lifecycle covers the complete process, starting from understanding a business problem and defining a use case to developing a model, evaluating its performance, deploying it, and integrating it into real-world applications.

### **Why do we need to understand the lifecycle?**

When developing Generative AI applications on cloud platforms, we need to understand the complete workflow.

For example, developing a RAG (Retrieval-Augmented Generation) application may involve:

1. Identifying the business problem.
2. Collecting PDF documents.
3. Extracting information from those documents.
4. Converting extracted information into vector embeddings.
5. Storing vectors in a vector database.
6. Selecting an appropriate LLM.
7. Connecting the LLM with the retrieved information.
8. Evaluating the application.
9. Deploying the application.
10. Integrating it with other applications.

Therefore, understanding the project lifecycle helps us organize the development process.

### **Cloud platforms covered in this series**

The instructor mentions the following cloud platforms:

- **AWS:** Amazon Web Services, particularly AWS SageMaker Studio.
- **Microsoft Azure:** Azure AI Studio.
- **GCP:** Google Cloud Platform.

The series initially focuses more on AWS, while also covering Azure and other cloud platforms.

Another important concept introduced is **LLMOps**, which becomes particularly important during model deployment, inference, and operational management.

## **2. Overview of the Generative AI Project Lifecycle**

The instructor divides the complete lifecycle into approximately 4–5 major stages.

The overall workflow can be represented as follows:

**1. Define the Use Case**

Understand the business problem and define the scope.

**2. Choose the Right Model**

Foundation models or custom LLMs.

**3. Adapt and Align Models**

Prompt engineering, fine-tuning and human feedback.

**4. Evaluate Models**

Measure performance using evaluation metrics.

**5. Optimize and Deploy Models**

Optimize inference and deploy through cloud platforms.

**6. Application Integration**

Build LLM-powered applications and integrate APIs.

The instructor groups some of these activities together, particularly adapting and aligning models and optimizing and deploying models.

Let's understand each stage in detail.

# **3. Step 1 – Define the Use Case**

First stage

The first step in any Generative AI project is **defining the use case**.

Before selecting a model or writing code, we must understand what problem we are trying to solve.

### **3.1 What is a use case?**

A use case describes the particular problem or requirement that we want to solve using Generative AI.

Different organizations have different requirements. Therefore, the use case depends on the company's business requirements.

### **Examples of Generative AI use cases**

The instructor mentions three examples:

**1. RAG Application**

A Retrieval-Augmented Generation application retrieves relevant information from external documents and uses that information to generate responses.

Example:

- A company has hundreds of PDF documents.
- Employees want to ask questions about company policies.
- The application retrieves relevant information from PDFs.
- An LLM generates answers using the retrieved information.

**2. Text Summarization Application**

An application that summarizes large amounts of text into shorter, meaningful content.

Example:

- Input: A lengthy business report.
- Processing: An LLM analyzes the report.
- Output: A concise summary containing important information.

**3. Chatbot Application**

An application that interacts with users through natural-language conversations.

Example:

- A customer-support chatbot.
- A banking assistant.
- An internal company knowledge assistant.

### **3.2 Defining the scope**

The instructor refers to this first stage as the **Scope** of the project.

Scope means identifying what the application needs to accomplish and what requirements are necessary to build it.

For example, suppose we decide to build a RAG application.

We need to identify the following requirements:

| Requirement     | Description                              |
| --------------- | ---------------------------------------- |
| Use case        | Develop a RAG application                |
| Input data      | PDF documents                            |
| Data processing | Extract text from PDFs                   |
| Embeddings      | Convert text into vectors                |
| Vector database | Store generated vectors                  |
| Retrieval       | Retrieve relevant information            |
| LLM             | Generate answers using retrieved context |

### **3.3 Example: Defining a RAG project scope**

Suppose an organization wants to develop an AI-powered document assistant.

The project scope would look like this:

**Project: Company Document Assistant**

**Problem:** Employees spend too much time searching through company PDF documents.

**Objective:** Develop an AI assistant that answers questions using company documents.

**Requirements:**

1. Collect PDF files.
2. Extract text from PDFs.
3. Split text into smaller chunks.
4. Generate vector embeddings.
5. Store embeddings in a vector database.
6. Retrieve relevant information.
7. Generate answers using an LLM.

**Expected output:** An AI chatbot that answers questions based on company documents.

**Important takeaway:** Never start developing a Generative AI application without first understanding the use case and defining its scope.

# **4. Step 2 – Choose the Right Model**

Second stage

After defining the use case, the next important step is selecting the appropriate model.

The instructor divides model selection into two major categories:

1. Using Foundation Models.
2. Building Custom LLMs.

## **4.1 Foundation Models**

A **Foundation Model** is a large, pre-trained AI model that can be adapted to perform different tasks.

These models are already trained on large amounts of data and can be directly used for various Generative AI applications.

The instructor mentions the following examples:

- OpenAI models.
- Llama 2.
- Llama 3.
- Google Gemini Pro.

[Chatte mit den besten KI-Modellen der Welt.](https://images.openai.com/static-rsc-4/5WMgkKYZPRc8FKemY4U2q-9SgbBfKC6LnjgRJhp12FkyjqYQq4WTU8kliZxAQUobXMJLDXGnT0xo0D9bj1RUhAZeS-AFAyZmL4-OKw_eCN2bGTcubYYvlMYXbichcH6tDbjOAkp088W09tpvel4Hvv9kgFV3iKobqn5tdJksZZU?purpose=inline)

**OpenAI**

Foundation models for different generative AI tasks.

[Llama AI: Mô Hình Xử Lý Ngôn Ngữ Lớn Phát Triển Bởi Meta AI](https://images.openai.com/static-rsc-4/jPUUOZrcFNazzcfFkUcoP8-2gTezhwq0PXPY3Kn_TQz30X-D3nWL5m3SkSWDXoah5Qd5rjY5hQltEsrJnu4fwifs6RtvjoaNy4nGCvxdK1I6P97bSnt2ujXiM6o09OczFj85Sxzj1agPObxwtWwOSWWLlMAPLISbNd8hvA_Jjss?purpose=inline)

**Llama 2 and Llama 3**

Pre-trained large language models.

[Gemini – Google’s AI Assistant for Smart Conversations & Productivity – Daidu.ai](https://images.openai.com/static-rsc-4/ptJvxAnbpHSz9oKwhiZCWU9MTvmPl997rGrZd4wqTgvg18xJPt8X3ASwCANnmkTN4cvnMJqTW5csYg-Wx_SyU_pL6waVf_YLfxdwlsLklzd2H22udrktQ6oVGaeLOvjKRl8y4lJCZGtYV2I-4GwcwBjAGawfKX-wZYbv6TzRORU?purpose=inline)

**Google Gemini**

Foundation models developed by Google.

### **Why use Foundation Models?**

For most generic use cases, we do not need to build an LLM from scratch.

Instead, we can directly use an existing foundation model to solve the business problem.

For example:

Suppose we want to build a text summarization application.

We can:

1. Select an existing foundation model.
2. Provide the input text.
3. Give appropriate instructions through prompts.
4. Generate a summary.

This saves considerable development effort.

### **Fine-tuning Foundation Models**

The instructor also explains that foundation models can be fine-tuned.

Suppose a company is using a foundation model for its business requirements.

However, the company wants the model to behave better with its own custom data.

In that case, it can fine-tune the existing foundation model.

The instructor specifically mentions **LoRA (Low-Rank Adaptation)** as a technique for fine-tuning models.

The basic idea is:

**Pre-trained Foundation Model**

**Fine-tuning using LoRA**

Adapt the model to specific requirements.

**Domain-adapted Model**

Example:

A company has an existing foundation model but wants it to perform better on domain-specific business tasks.

It can use its custom training data and fine-tuning techniques to adapt the model.

## **4.2 Custom LLM – Building a Model from Scratch**

The second category is building a completely custom LLM.

According to the instructor, a custom LLM in this context means building your own language model from scratch.

Unlike using an existing foundation model, this approach involves developing and training the model yourself.

### **Why would a company build its own LLM?**

Some companies may want to develop their own models for specific business use cases.

Potential benefits include:

- Greater control over model development.
- Ability to design models for specific requirements.
- Control over training data and model behavior.
- Customization according to business needs.

### **Challenges of building a custom LLM**

The instructor highlights some important challenges:

**1. Large resource requirements**

Building an LLM from scratch requires substantial computational and other resources.

**2. Model hallucination**

We need to take care of hallucinations, where the model generates incorrect or unsupported information.

**3. Training complexity**

Training an LLM requires significant effort and resources.

Therefore, building a model from scratch is not always the best choice.

### **Foundation Models vs Custom LLM**

| Parameter      | Foundation Model                       | Custom LLM                            |
| -------------- | -------------------------------------- | ------------------------------------- |
| Starting point | Existing pre-trained model             | Built from scratch                    |
| Training       | Already pre-trained                    | Requires model training               |
| Customization  | Prompting and fine-tuning              | Designed around specific requirements |
| Resources      | Comparatively lower development effort | Significant resources                 |
| Use case       | Generic and specialized applications   | Highly specific requirements          |

**Important takeaway:** Model selection depends on the business use case, requirements, available resources, and desired level of customization.

# **5. Step 3 – Adapt and Align Models**

After selecting the model, the instructor introduces three major activities that can be performed to develop or adapt the model.

These are:

1. Prompt Engineering.
2. Fine-tuning.
3. Alignment using Human Feedback.

The instructor groups these activities under the concept of **Adapt and Align Models**.

## **5.1 Prompt Engineering**

Prompt engineering is the process of designing appropriate instructions or prompts to guide an LLM toward the desired output.

It allows us to solve different use cases using an existing model without necessarily changing its underlying parameters.

### **Example**

Suppose we want to summarize a business report.

We can provide the following prompt:

```plaintext
You are a professional business analyst.

Summarize the following report.

Requirements:
1. Identify the key findings.
2. Highlight important business trends.
3. Mention significant risks.
4. Keep the summary concise.

Report:
[Insert report here]
```

The LLM processes the prompt and generates a summary according to the instructions.

### **Workflow**

1. Select an existing foundation model.
2. Understand the required output.
3. Design an appropriate prompt.
4. Pass the prompt to the model.
5. Analyze the generated response.
6. Improve the prompt if necessary.

The important point is that prompt engineering can help solve use cases without building an entirely new model.

## **5.2 Fine-tuning**

Fine-tuning involves adapting an existing pre-trained model using additional training data.

The objective is to make the model perform better for a particular task or domain.

### **Example**

Suppose we have a foundation model that performs general text generation.

A company wants to use it for specialized financial-report analysis.

We can fine-tune the existing model using suitable financial-domain training data.

The resulting model is adapted to the specific requirements.

### **Fine-tuning workflow**

**Pre-trained Model**

**Prepare Custom Training Dataset**

**Fine-tuning**

**Fine-tuned Model**

The instructor mentions that fine-tuning has already been discussed in other videos in the Generative AI and LangChain playlist.

He also mentions LoRA as a fine-tuning technique.

## **5.3 Alignment – Training with Human Feedback**

The third important activity is aligning the model or training it using human feedback.

The instructor describes this as:

**Training with Human Feedback.**

Human feedback is an important part of training and aligning language models.

The purpose is to guide the model toward producing responses that better satisfy human expectations.

### **Basic concept**

1. The model generates responses.
2. Human feedback is used to assess those responses.
3. Feedback helps guide the model's behavior.
4. The model is trained or aligned using this feedback.

The instructor emphasizes that this is an important mechanism used while training LLMs.

**LLM**

**Generated Responses**

**Human Feedback**

**Model Alignment**

**Improved Model Behavior**

The transcript does not provide the detailed mathematical implementation of human-feedback training.

### **Comparison of the three approaches**

| Approach                 | Main purpose                               |
| ------------------------ | ------------------------------------------ |
| Prompt Engineering       | Guide model behavior using instructions    |
| Fine-tuning              | Adapt model using additional training data |
| Human Feedback Alignment | Align model behavior using human feedback  |

**Important takeaway:** After selecting a model, we can use prompting, fine-tuning, and alignment techniques to make it suitable for the required application.

# **6. Step 4 – Model Evaluation**

Performance assessment

After adapting and aligning the model, the next step is evaluation.

### **6.1 What is model evaluation?**

Model evaluation means checking how well the model performs after applying the required development and adaptation steps.

We need to determine whether the model is actually capable of solving the intended use case.

The instructor emphasizes that evaluation involves different performance metrics.

### **6.2 Why is evaluation important?**

Suppose we develop a chatbot for a company.

The chatbot may generate responses, but that does not automatically mean it is performing correctly.

We need to assess:

- Whether the generated answers are correct.
- Whether the model solves the intended use case.
- Whether the model's performance is improving.
- Whether the model is ready for deployment.

### **6.3 Evaluation workflow**

1. Prepare the model.
2. Run the model on evaluation inputs.
3. Examine its generated outputs.
4. Measure performance using appropriate metrics.
5. Analyze the results.
6. Determine whether the model meets the requirements.

### **Performance metrics**

The instructor mentions that different performance metrics will be used but does not specify individual metrics or provide their formulas in this lecture.

Therefore, the key concept from this section is:

**A model should not be considered ready simply because it generates outputs. Its performance must be evaluated using suitable metrics.**

### **When is the model ready?**

The instructor explains that if the model is successfully solving the use case and its performance metrics are improving, it can be considered ready to move toward deployment.

# **7. Step 5 – Optimize and Deploy Models**

Deployment stage

Once the model has been prepared and evaluated, the next stage is deployment.

However, deployment is not just about making the model available.

The instructor highlights that we also need to optimize the model, particularly for inference.

### **7.1 What is model deployment?**

Model deployment means making a trained or adapted model available so that applications and users can interact with it.

For example:

- Deploying a chatbot model.
- Making a summarization model accessible through an API.
- Hosting an LLM on a cloud platform.

### **7.2 What is inference?**

Inference is the process of using an already-trained model to generate predictions or outputs for new inputs.

For an LLM:

- Input: User's prompt.
- Processing: The deployed LLM generates a response.
- Output: Generated text.

Example:

```plaintext
User:
Explain Generative AI.

        |
        v

Deployed LLM

        |
        v

Generated Response:
Generative AI refers to AI systems
that generate new content.
```

### **7.3 Why is inference optimization important?**

The instructor particularly emphasizes inference speed.

He explains that even if we successfully develop or fine-tune a model, it cannot be used effectively if inference is not sufficiently fast.

Consider an application where thousands of users interact with an LLM.

If every request takes too long, the application will provide a poor user experience.

Therefore, inference optimization becomes extremely important.

The instructor's central point is:

**Building and fine-tuning a model is not enough. We must also make sure that the model can perform inference efficiently.**

### **7.4 Model optimization and deployment workflow**

1. Prepare the final model.
2. Optimize the model for inference.
3. Select an appropriate deployment environment.
4. Deploy the model.
5. Make it accessible for application integration.
6. Ensure that inference is sufficiently efficient.

# **8. LLMOps – Large Language Model Operations**

The instructor specifically emphasizes LLMOps during the deployment and inference stage.

### **8.1 What is LLMOps?**

LLMOps refers to the operational practices and infrastructure used to deploy, manage, monitor, and maintain Large Language Models in production environments.

It becomes important when we move from model development to real-world application usage.

### **8.2 Why is LLMOps important?**

The instructor explains that the series will focus considerably on different LLM platforms because inference is extremely important.

We may be able to build an LLM application using an existing framework, dataset, and model-training template.

However, making that application perform well in production is a different challenge.

For example:

- Model deployment.
- Inference optimization.
- Managing model endpoints.
- Supporting application requests.
- Selecting appropriate cloud infrastructure.

These activities make LLMOps important.

### **8.3 Cloud platforms and LLMOps**

The instructor mentions the following platforms:

[Mitch's Portfolio](https://images.openai.com/static-rsc-4/kR0GYbQjOEjpGF49dzRf0WXLFyFUhm17eJq28D5F49J19euydxs9_UAZ9_3ZI0sqgmURhdWeUab6YVe5U1OK8pxUBWRGcGQL0rmPD5Ema7mhMyGOV2xl2e3TZ_NhBspDZ81VXaID2dkQH-WcmgLqr6Mmqy-VDnlXVx17zxjk1RE?purpose=inline)

**Amazon Web Services (AWS)**

AWS SageMaker Studio and cloud-based model deployment.

[Офісний додаток Microsoft Azure SQL Edge - 3 year Subscription Commercial (DG7GMGF0GJC2_0001_P3Y_T) купити — Game-X](https://images.openai.com/static-rsc-4/qcOwOQ39nNj08oQpIsyEXEv3Je2dvZ44ZbKUTH0uDuEttPB-nk3qZo-WpYA7-4TaVqh8bTgyawoaqnTf3cxRsQS2omwS_J9mhHNtNGbiRKGYnwsfm6FGjsAN3_GNm22Ip_IlzoU8pIc3UN8lPGM8vlX3-ZIVX5myhr716Gt-Dig?purpose=inline)

**Microsoft Azure**

Azure AI Studio and OpenAI services.

[Strala - Delivering Optimal Claim Outcomes](https://images.openai.com/static-rsc-4/ovECQrdMvltNejtF8HGeo7fq6TKhNdX9sjBGslc8S1Y-jxgpt6AO8Qovm61HXKFqzDeCAoyhJpoPayLSHUSWt5Eb1fsNT4JPFSLkrTE5hkzns4YQNICW_sCg4dpha7MdYvNU8W7oCNEA_0SjHlUmcF2SxCk7epHMhD_f21ZuDtw?purpose=inline)

**Google Cloud Platform (GCP)**

Cloud infrastructure and model inference services.

The instructor also mentions that Microsoft Azure AI Studio provides access to OpenAI services.

The initial focus of the lecture series will be on AWS.

### **8.4 Groq and inference techniques**

The instructor gives Groq as an example of an inference platform.

He mentions that Groq uses an inference technique referred to in the transcript as **LP**.

The transcript does not explain the technical details of this technique.

The broader lesson is that developers should understand multiple inference approaches and platforms rather than relying on only one.

### **Why should we learn multiple inference platforms?**

Because different platforms can provide different approaches to running models efficiently.

The instructor plans to demonstrate multiple platforms that can improve inference performance.

**Important takeaway:** In production Generative AI applications, inference performance is a critical factor. LLMOps and cloud platforms help us manage this stage.

# **9. Step 6 – Application Integration**

After optimizing and deploying the model, the next step is application integration.

The instructor explains that deployment alone is not the final objective.

We must integrate the deployed model with other applications.

### **9.1 What is application integration?**

Application integration means connecting the deployed model with applications or services so that they can use the model's capabilities.

The instructor specifically mentions creating APIs and integrating them with different applications.

### **9.2 Basic application integration workflow**

1. Deploy the optimized model.
2. Create or expose an API.
3. Connect the API with an application.
4. Send user requests through the application.
5. Forward requests to the deployed model.
6. Receive generated responses.
7. Display the results to users.

### **Example: LLM-powered chatbot**

Suppose we have deployed an LLM on AWS.

Now we want to develop a chatbot using that model.

The workflow would look like this:

**User Interface**

User enters a question.

**Application Backend**

**API Integration**

**Deployed LLM**

**Generated Response**

**Response Displayed to User**

### **9.3 Building LLM-powered applications**

Once integration is complete, we can build different LLM-powered applications.

Examples include:

- Chatbots.
- Text summarization applications.
- RAG applications.
- Business assistants.
- Document question-answering applications.

The instructor emphasizes that once the integration is complete and APIs are available, the focus shifts toward building solutions that solve different business use cases.

# **10. Complete Generative AI Project Lifecycle – Consolidated View**

Let's combine all the stages into one workflow.

| Stage | Activity                   | Main objective                                         |
| ----- | -------------------------- | ------------------------------------------------------ |
| 1     | Define the use case        | Identify the problem and project scope                 |
| 2     | Choose the right model     | Select a foundation model or build a custom LLM        |
| 3     | Adapt and align models     | Use prompt engineering, fine-tuning and human feedback |
| 4     | Evaluate models            | Measure model performance                              |
| 5     | Optimize and deploy models | Improve inference and deploy to cloud                  |
| 6     | Application integration    | Connect APIs and build LLM-powered applications        |

### **Complete lifecycle diagram**

[Generative AI Lesson 1: Prompt Engineering & LLM Fine Tuning | by Debasish Dutta | Medium](https://images.openai.com/static-rsc-4/v8cvSNftgtQsy_u0NLeBGsPuJSSEFCUgFp6ni2Jo5-VucFdHHOdVhzMG7ztK5BmnI-AMGJ7D5FrEZCmPwKLXF2B1IYJ3lfTuxFpZCwcjM2RU0YOb-ryLLkakuHZpOV2RPQBWFPBYPihKU-IHZO5Rlv-lbJh2V6DGsmbPwPo6bF8?purpose=inline)

[medium.com](https://medium.com/%40ai_academy/generative-ai-lesson-1-prompt-engineering-llm-fine-tuning-78dbe9b81f19?utm_source=chatgpt.com)

The complete flow is:

```plaintext
GENERATIVE AI PROJECT LIFECYCLE
              |
              v
       DEFINE USE CASE
              |
              v
       CHOOSE THE MODEL
              |
       +------+------+
       |             |
       v             v
 FOUNDATION       CUSTOM LLM
   MODEL          FROM SCRATCH
       |             |
       +------+------+
              |
              v
     ADAPT AND ALIGN MODELS
              |
       +------+------+------+
       |             |       |
       v             v       v
     PROMPT       FINE-    HUMAN
   ENGINEERING    TUNING   FEEDBACK
              |
              v
       MODEL EVALUATION
              |
              v
    OPTIMIZE AND DEPLOY
              |
              v
       APPLICATION
        INTEGRATION
              |
              v
      CREATE LLM-POWERED
         APPLICATIONS
```

# **11. Important Concepts to Remember**

| Concept                 | Meaning                                                               |
| ----------------------- | --------------------------------------------------------------------- |
| Use Case                | Problem that the Generative AI application aims to solve              |
| Scope                   | Requirements and boundaries of the project                            |
| Foundation Model        | Existing pre-trained model that can be used for different tasks       |
| Custom LLM              | Language model developed and trained from scratch                     |
| Prompt Engineering      | Designing instructions to guide an LLM                                |
| Fine-tuning             | Adapting an existing pre-trained model using additional training data |
| LoRA                    | Low-Rank Adaptation technique used for fine-tuning                    |
| Human Feedback          | Feedback used to guide model alignment                                |
| Evaluation              | Measuring how well a model performs                                   |
| Inference               | Generating outputs using a trained model                              |
| Model Optimization      | Improving model execution and inference efficiency                    |
| Deployment              | Making a model available for application usage                        |
| LLMOps                  | Operational practices for managing LLMs                               |
| Application Integration | Connecting deployed models to applications through APIs               |

# **12. Important Interview Questions and Answers**

**Q1. What are the major stages of the Generative AI project lifecycle?**

The major stages are defining the use case, selecting the model, adapting and aligning the model, evaluating its performance, optimizing and deploying it, and integrating it with applications.

**Q2. What is the difference between a foundation model and a custom LLM?**

A foundation model is an existing pre-trained model that can be directly used or fine-tuned. A custom LLM is developed and trained from scratch for specific requirements.

**Q3. What is the purpose of defining the use case?**

It helps identify the business problem, project requirements, necessary data, and technologies required to develop the application.

**Q4. What are the three activities involved in adapting and aligning models in this lecture?**

- Prompt engineering.
- Fine-tuning.
- Training with human feedback.

**Q5. What is LoRA?**

LoRA stands for Low-Rank Adaptation. It is a technique used to fine-tune pre-trained models efficiently.

**Q6. Why is model evaluation necessary?**

It helps determine whether the model is performing correctly and whether it satisfies the requirements of the intended use case.

**Q7. What is inference?**

Inference is the process of using a trained model to generate outputs for new inputs.

**Q8. Why is inference optimization important?**

Because slow inference can negatively affect application performance and user experience, even if the model itself is well-trained.

**Q9. What is LLMOps?**

LLMOps involves the operational practices and infrastructure used to deploy, manage, and maintain LLMs in production.

**Q10. Why is application integration necessary?**

It connects deployed models to real applications through APIs, allowing users to access their capabilities.

**Q11. Which cloud platforms are mentioned in the lecture?**

AWS, Microsoft Azure, and Google Cloud Platform.

**Q12. Which AWS platform is mentioned?**

AWS SageMaker Studio.

**Q13. Which Azure platform is mentioned?**

Azure AI Studio.

**Q14. Why might a company build a custom LLM?**

To develop a model specifically designed around its requirements, although doing so requires substantial resources and introduces training and hallucination challenges.

# **13. Final Revision – What You Should Remember**

**Generative AI Project Lifecycle**

1. **Define the Use Case**

   Understand the business problem and identify the project scope. Examples: RAG, chatbot, text summarization.
2. **Choose the Right Model**

   Decide whether to use an existing foundation model or develop a custom LLM from scratch.
3. **Adapt and Align Models**

   Use prompt engineering, fine-tuning (LoRA), and human feedback.
4. **Evaluate Models**

   Measure model performance using suitable evaluation metrics.
5. **Optimize and Deploy Models**

   Optimize inference and deploy models using cloud platforms and LLMOps.
6. **Application Integration**

   Create APIs, connect applications, and build LLM-powered solutions.

**The most important message from this lecture:**

Developing a Generative AI application is not just about selecting an LLM or fine-tuning it. It involves the complete journey from identifying a business problem to deploying an optimized model and integrating it into real-world applications.

The instructor particularly emphasizes learning cloud platforms and inference optimization because building a model is only one part of successfully delivering a production-ready Generative AI solution.

*Notes coverage:* All major concepts, examples, comparisons, cloud platforms, and workflow steps discussed in the supplied transcript have been retained. The transcript does not contain executable code, terminal commands, or actual implementation steps, so none have been invented or added.