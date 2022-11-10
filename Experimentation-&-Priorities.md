# Experimentation

## Artificial Intelligence Prototype

In the last decade, tools for the creation of Artificial Intelligence have advanced to the point where development can now take a relatively short amount of time.

### Tools

We plan to use the following tools:

- The popular machine learning Python library [TensorFlow](https://www.tensorflow.org/), which also allows us to hire many experienced programmers to work on our AI
- [GitHub Enterprise](https://github.com/enterprise) to use as a centralized hub for all of our source code, bug tracking, and project management
- [Amazon SageMaker](https://aws.amazon.com/sagemaker/) on which our AI will be trained and managed

### Approach

Înter10r's approach will be as follows:
1. Hire at least 30 real interior designers to provide training data
2. Use at least 1,000 2D models of houses, apartments, etc. provided by those real interior designers as training data for the AI
3. Provide the following inputs to the AI:
   - Room dimensions
   - Furniture types and sizes
   - Number of residents
4. Improve the AI's model by utilizing real interior designers to grade the AI's outputs with the following criteria on a scale of 1 to 10:
   - Aesthetics, with 1 being absolutely dreadful
   - Comfort
   - Fire safety, with 1 being illegal
5. Use customer's data with consent as training data to improve AI

TODO: Note on how AI might not necessarily replace actual interior designers (compare to AI art)

TODO: Clean this up

How to pay real interior designers when AI uses their design

Cheap first experiment, use open source AI tools, figure out what type of AI works best here?
Begin with simpler AI operating on 2d layout of a room
Develop AI to take a 3D map of a room and determine types of furniture in it?
Can train AI on data from customers, can have algorithm that adjusts to tastes of customers

Allow interior designers to contact us, can give us their opinion on the AI and how it performs

## The App

An application available for desktop and mobile devices is what gives our customers access to our powerful AI system.

## Tools

For mobile devices (Android, iOS, etc.), we will use [MAUI, a C# GUI framework](https://learn.microsoft.com/en-us/dotnet/maui/)

For desktop devices, development will use [C# with Blazor](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor), which allows us to run C# code on the web browser via [WebAssembly](https://webassembly.org/)

Utilizing the same language allows us to share common logic code that is not specific to a given target platform.

# Priority

As the AI will be the backbone of our business model, development of our algorithm is our highest priority. As such, we'll be spending a majority of our first several business cycles training the AI using designer, user, and QA tester feedback. As our product expands and we gather more users, we'll have more data to operate with, and thus give our AI more opportunities to learn and improve.