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
