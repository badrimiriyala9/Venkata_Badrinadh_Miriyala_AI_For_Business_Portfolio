# Applied AI Solutions for Business and Technology<br>
**Venkata Badri Nadh Miriyala**<br>

This portfolio brings together seven hands-on machine learning projects, from comparing classification models to identifying spam in text messages. The projects cover data preprocessing, model tuning, evaluation, and visualization.<br>

## Reflection<br>

### What I learned across the modules<br>
I began this course wanting to understand how a machine learning model learns from a dataset and how to tell whether its predictions are useful. The Machine Learning Review gave me a starting point for answering those questions. I learned to identify what one observation represents, which features would be available when making a prediction, and what outcome I wanted to predict. The classification module showed me why separating training data from test data matters. A model can perform well on examples it has already seen and still make poor predictions on new ones.<br>

Studying support vector machines, decision trees, and artificial neural networks helped me understand how different models approach the same prediction task. A support vector machine looks for a boundary between classes. A decision tree reaches a prediction through a series of decisions that I can trace and explain. An artificial neural network learns patterns through layers of connected units. The dimensionality reduction module taught me that a dataset with many features can sometimes be represented by fewer components. I also learned to interpret those visualizations carefully because a two-dimensional plot shows only part of the information in the original data.<br>

The natural language processing project brought these ideas together through SMS spam classification. A message is meaningful to a person as written, but a classifier needs a numerical representation of its text. This project helped me connect preprocessing decisions to the final prediction. It also made evaluation more concrete. A legitimate message sent to a spam folder and a spam message delivered to an inbox are both errors, but they have different consequences for the person receiving the message.<br>

### Skills I developed<br>
I developed a more systematic approach to data preprocessing, model tuning, and visualization. When preparing data, I learned to check the structure of the dataset, identify the target variable, and consider how each feature should be represented. I also learned why preprocessing steps that learn from data, such as scaling numerical features or building a text vocabulary, should be fitted using the training data. This keeps information from the test set from influencing the model before evaluation.<br>

Model tuning taught me to connect each adjustment to a specific question. For example, increasing a decision tree’s depth allows it to learn more detailed rules, but those rules may capture patterns that occur only in the training data. Comparing training and validation performance helps me judge whether the additional complexity is useful. I also learned to look beyond a single accuracy score. A confusion matrix shows which classes the model confuses, while precision and recall help explain the trade-off between false alarms and missed cases. These tools strengthened my ability to explain what a result means in practical terms.<br>

### How these projects prepare me for real-world machine learning tasks<br>
As a software developer, I can apply these lessons when deciding whether a machine learning system fits into an existing business workflow. For example, if a team wanted to classify incoming support tickets, I would first clarify which categories the team uses, what information is available when a ticket arrives, and what happens if an urgent ticket is routed incorrectly. Those answers would guide my choice of training data, evaluation metrics, and cases that need human review. The course prepared me to connect a model’s performance to the decision it supports and to explain its limitations to the people who will use it.<br>

## AI Statement<br>
I used generative AI throughout these projects to understand machine learning concepts, troubleshoot Python code in Google Colab, and interpret model results. When a notebook produced an error or an unexpected result, I used the specific code, error message, or output to ask a focused question. I then ran the suggested change and compared the new output with what I expected. This process helped me explain how the code worked and recognize when a suggestion needed further testing. I also used AI to explore what evaluation metrics mean in practice. In SMS spam classification, for example, a legitimate message flagged as spam has a different consequence from a spam message that reaches the inbox. Thinking through that distinction helped me explain why a model’s usefulness depends on the errors it makes as well as its overall accuracy.<br>

## Projects Completed in This Course<br>
**Project 1 · Chapter 1:** Machine Learning Review<br>
**Project 2 · Chapter 3:** Classification<br>
**Project 3 · Chapter 5:** Support Vector Machines<br>
**Project 4 · Chapter 6:** Decision Trees<br>
**Project 5 · Chapter 8:** Dimensionality Reduction<br>
**Project 6 · Chapter 10:** Artificial Neural Networks<br>
**Project 7 · Chapter 16:** Natural Language Processing<br>

## Link to the Project Notebooks<br>
[View all seven projects in Google Drive] (https://drive.google.com/drive/folders/1yPw-QTVP8W2JDV29pYtm1YS7r1kOsoxO?usp=sharing)
