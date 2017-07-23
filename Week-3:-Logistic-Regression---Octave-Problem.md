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
### Main Function
```
%% ==================== Part 1: Plotting ====================
plotData(X, y);

% Labels and Legend
xlabel('Exam 1 score')
ylabel('Exam 2 score')

% Specified in plot order
% legend('Admitted', 'Not admitted')

%% ============ Part 2: Compute Cost and Gradient ============
%  Setup the data matrix appropriately, and add ones for the intercept term
[m, n] = size(X);

% Add intercept term to x and X_test
X = [ones(m, 1) X];

% Initialize fitting parameters
initial_theta = zeros(n + 1, 1);

% Compute and display initial cost and gradient
[cost, grad] = costFunction(initial_theta, X, y);

fprintf('Cost at initial theta (zeros): %f\n', cost);
fprintf('Gradient at initial theta (zeros): \n');
fprintf(' %f \n', grad);

% Compute and display cost and gradient with non-zero theta
test_theta = [-24; 0.2; 0.2];
[cost, grad] = costFunction(test_theta, X, y);

fprintf('\nCost at test theta: %f\n', cost);
fprintf('Gradient at test theta: \n');
fprintf(' %f \n', grad);

%% ============= Part 3: Optimizing using fminunc  =============
%  Set options for fminunc
options = optimset('GradObj', 'on', 'MaxIter', 400);

%  Run fminunc to obtain the optimal theta
[theta, cost] =	fminunc(@(t)(costFunction(t, X, y)), initial_theta, options);

% Print theta to screen
fprintf('Cost at theta found by fminunc: %f\n', cost);
fprintf('theta: \n');
fprintf(' %f \n', theta);

% Plot Boundary
plotDecisionBoundary(theta, X, y);

% Put some labels 
hold on;
% Labels and Legend
xlabel('Exam 1 score')
ylabel('Exam 2 score')

% Specified in plot order
legend('Admitted', 'Not admitted')

%% ============== Part 4: Predict and Accuracies ==============
prob = sigmoid([1 45 85] * theta);
fprintf(['For a student with scores 45 and 85, we predict an admission probability of %f\n'], prob);

% Compute accuracy on our training set
p = predict(theta, X);

fprintf('Train Accuracy: %f\n', mean(double(p == y)) * 100);

```
### Predictions
```
function p = predict(theta, X)

m = size(X, 1); % Number of training examples
p = zeros(m, 1);
p = sigmoid(X * theta)>=0.5 ;

end
```
## Complete function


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

### Feature mapping
One way to t the data better is to create more features from each data point. We will map the features into all polynomial terms of `x1` and `x2` up to the sixth power.
```
function out = mapFeature(X1, X2)
degree = 6;
out = ones(size(X1(:,1)));
for i = 1:degree
    for j = 0:i
        out(:, end+1) = (X1.^(i-j)).*(X2.^j);
    end
end

end
```

### Cost Function
```
function [J, grad] = costFunctionReg(theta, X, y, lambda)
% Initialize some useful values
m = length(y); % number of training examples
J = 0;
grad = zeros(size(theta));

hypo = sigmoid(X * theta);
first = -y' * log(hypo);
second = (1-y)' * log(1 - hypo);
J = (1 / m) * sum(first - second) + (lambda / (2 * m)) * sum(theta(2:length(theta)).*theta(2:length(theta)))

grad = (1 / m) * sum( X .* repmat((sigmoid(X*theta) - y), 1, size(X,2)) );
grad(:,2:length(grad)) = grad(:,2:length(grad)) + (lambda/m)*theta(2:length(theta))';

end
```