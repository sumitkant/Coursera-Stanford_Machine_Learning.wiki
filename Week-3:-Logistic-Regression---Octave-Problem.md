# Logistic Regression
## Problem
Build a logistic regression model to predict whether a student gets admitted into a university. Suppose that you are the administrator of a university department and you want to determine each applicant's chance of admission based on their results on two exams. You have historical data from previous applicants that you can use as a training set for logistic regression. For each training example, you have the applicant's scores on two exams and the admissions decision.

Your task is to build a classication model that estimates an applicant's probability of admission based the scores from those two exams.

## Approach
### Load data
```
data = load('ex2data1.txt');
X = data(:, [1, 2]); y = data(:, 3);
```
### Plotting Data
```
function plotData(X, y)

% Create New Figure
figure;
positive = find(y == 1) % Finding index of positives
negative = find(y == 0) 

plot(X(positive,  1), X(positive,  2),'k+', 'MarkerSize', 3 )
plot(X(negative,  1),X(negative,  2),'ko', 'MarkerFaceColor', 'y', 'MarkerSize', 3 )

xlabel('Exam 1 score')
ylabel('Exam 2 score')
legend('Admitted', 'Not admitted')

end
```

### Computing Sigmoid Function
```
function g = sigmoid(z)
g = zeros(size(z));
g = 1 ./ (1 + exp(-1 * z))
end
```

### Cost function and gradient
```
function [J, grad] = costFunction(theta, X, y)
m = length(y); % number of training examples
J = 0; % cost function
grad = zeros(size(theta)); % gradient

hypo = sigmoid(X * theta);
first = -y' * log(hypo);
second = (1-y)' * log(1 - hypo);
J = (1 / m) * sum(first - second); 

grad = (1 / m) * sum( X .* repmat((hypo - y), 1, size(X,2)) );

end
```

### Predictions
```
function p = predict(theta, X)

m = size(X, 1); % Number of training examples
p = zeros(m, 1);
p = sigmoid(X * theta)>=0.5 ;

end
```

# Regularized Logistic Regression

## Problem
you will implement regularized logistic regression to predict whether microchips from a fabrication plant passes quality assurance (QA). During QA, each microchip goes through various tests to ensure it is functioning correctly.

Suppose you are the product manager of the factory and you have the test results for some microchips on two dierent tests. From these two tests, you would like to determine whether the microchips should be accepted or rejected. To help you make the decision, you have a dataset of test results on past microchips, from which you can build a logistic regression model.

## Solution

### Load data
```
data = load('ex2data2.txt');
X = data(:, [1, 2]); 
y = data(:, 3);
```
### Plotting data
```
function plotData(X, y)

% Create New Figure
figure;
positive = find(y == 1) % Finding index of positives
negative = find(y == 0) 

plot(X(positive,  1), X(positive,  2),'k+', 'MarkerSize', 3 )
plot(X(negative,  1),X(negative,  2),'ko', 'MarkerFaceColor', 'y', 'MarkerSize', 3 )

% Labels and Legend
xlabel('Microchip Test 1')
ylabel('Microchip Test 2')

% Specified in plot order
legend('y = 1', 'y = 0')

end
```