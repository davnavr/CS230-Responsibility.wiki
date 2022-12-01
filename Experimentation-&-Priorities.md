# Experimentation

## Artificial Intelligence Prototype

In the last decade, tools for the creation of Artificial Intelligence have advanced to the point where development can now take a relatively short amount of time.

### Tools

We plan to use the following tools:

- The popular machine learning Python library [TensorFlow](https://www.tensorflow.org/), which also allows us to hire many experienced programmers to work on our AI
- [GitHub Enterprise](https://github.com/enterprise) to use as a centralized hub for all of our source code, bug tracking, and project management
- [Amazon SageMaker](https://aws.amazon.com/sagemaker/) on which our AI will be trained and managed
- [Microsoft Power BI](https://learn.microsoft.com/en-us/power-bi/fundamentals/power-bi-overview) to collect and produce reports on large amounts of customer data

#### THIS SECTION IS UNDER CONSTRUCTION PER TEACHER REQUEST ####

### Experiment

(Revised on December 1st)

#### Stage 1

The goal of this experiment is to determine whether an AI system is able to generate aesthetically pleasing rooms, as it will serve as the basis for our entire business model.

We will hire 30 interior designers to create 300 2D models of various apartments and houses as our initial training data for our Generator AI. Our Generator AI will first initially work by being given a empty 2D grid layout of a room, and a list of 2D models of furniture to place and rearrange. This initial training stage is expected to take 1 year, while we gather subjects for our next stage.

#### Stage 2

Concurrent with stage 1, we will assemble 100 consumers for use as test subjects for grading the AI's designs after stage 1.

After the completion of stage 1, we will review the Generator AI's output with two groups: our interior designers, and a showroom full of 100 consumers. We will ask our reviewers to rate the Generator AI's output for 50 of its designs on the following criteria, on a scale of 1 to 10, with 1 being terrible:
- Aesthetics
- Comfort
- Fire Safety

Obviously our methodology is a bit limited when it comes to comfort and aesthetics, as these are rather subjective subjects. As such we will make sure that our test consumers are assembled from a random sample of the population to prevent skewing in any one particular aesthetic direction. We will also survey each test consumer's aesthetic preferences at the start of the test, so we can know if the styles the AI comes up with scores well based on those criteria.

We will also ask the following questions:
- "Why did you give these ratings for this design?"
- "If there is anything that stood out to you about this particular design, what was it?"
- And any other clarifying questions

#### Stage 3

After gathering ratings on all 50 of the Generator AI's first designs, we now have an idea of what people view as aesthetically pleasing in terms of interior design. We will then create a new Critic AI, with those 50 designs and their corresponding ratings as its first inputs, to eventually guide the Generator AI in generating good designs. The Critic AI will be trained to give similar scores to the scores gathered in stage 2, and will output a final quality score, on a scale of 1-100, that ranks how good the Generator AI's output was, and can be used to guide the Generator AI on what designs are acceptable by preferring higher final scores.

The Critic AI will also be further trained by working with the 300 initial designs provided by our 30 interior designers. It will go through and generate those same 1-10 ratings for each of the designs, which will be compared with the 1-10 ratings provided by the other 29 interior designs that did not design the particular design. We will aim for our Critic AI to be the guide for the Generator AI, rejecting designs that are bad while keeping those that are good.

Our initial experiment allows us to determine the quality of our AI's output, allowing us to catch critical bugs relating to aspects of the room such as its fire safety. With our initial AI system, we can then build on our model later for more ambitious features, such as utilizing 3D models of rooms.

## The App

An application available for desktop and mobile devices is what gives our customers access to our powerful AI system.

### Tools

For mobile devices (Android, iOS, etc.), we will use [MAUI, a C# GUI framework](https://learn.microsoft.com/en-us/dotnet/maui/) to create simple applications that delivers our product into our customer's hand.

For desktop devices, development will use [C# with Blazor](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor), which allows us to run C# code on the web browser via [WebAssembly](https://webassembly.org/) alongside the [HTML](https://www.w3docs.com/learn-html/html5-introduction.html) and [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) that describes the content of our websites. 

While Python is popular with data scientists and contains many tools for AI, a modern language such as C# avoids the memory management problems of languages of C/C++ while providing features that make development easier such garbage collection and static typing which dynamically-typed languages lack. Utilizing the same language for mobile and desktop also allows us to share common logic code that is not specific to a given target platform, such as code for communicating with our AI.

To utilize the above effectively, we also take advantage of the following services:
- [Microsoft Azure](https://azure.microsoft.com/en-us/resources/developers/net/) to run our C# applications and support our desktop and mobile apps
- [Microsoft LUIS](https://azure.microsoft.com/en-us/products/cognitive-services/conversational-language-understanding/#overview) to add natural language processing to our applications, turning our customer's sentences into products tailored for them

### Approach

Concurrent with the development of our AI prototypes, our programmers will work on the following projects on GitHub:
- Development of common code for communication with our servers and AI, serving as the backbone for the following projects.
- Development of a website to interact and use our AI, allowing developers, early customers, and other interested parties to try and test our product
- Development of a mobile app to give the everyday consumer easy access to our services

# Priorities

As the AI will be the backbone of our business model, development of our algorithm is our highest priority. As such, we'll be spending a majority of our first several business cycles training the AI using designer, user, and QA tester feedback. As our product expands and we gather more users, we'll have more data to operate with, and thus give our AI more opportunities to learn and improve.

Additionally, AI is coming under scrutiny in these past years for the potential to harm, so we must plan for and respond to the impacts our product has on the interior design market, specifically:
- Acknowledging, hiring, and compensating interior designers for use as training data for our AI
- Ensuring training data is not already the intellectual property of other interior designers
- Ensuring training data from customers has been obtained with permission
