
## Dataset 

The dataset is is the medical history of 6485 patients where each row is the no. of visits of that patient recorded with the symptom diagnosed in terms of IICR mental health codes.

If there is no symptom diagnosed, it is blank. So most data set is blank

* Min no of visits: 1
* Max no. of visits: 1286 visits
* Dimensions: 6485 x 1286
* Sparsity/Empitness: 98.76% 

The Dataset is 84% empty
So we need to truncate the dataset

##Dataset Truncation
As the Avg. no of visits is 5 which is way too much skewed in range(1-1286)
We decided to truncate it to 8% of the column strength i.e. 102 visits. (length of each row)
* Sparsity: 94.32%

##Dataset Processing
We split the dataset with 2 adjacent symptom pairs for analysis.
* Dimensions:36765 rows, 2 columns
36765 rows, 2 columns (26927 unique combinations; 73.24 %)
* There are 73.24% unique adjacent symptoms which would surely make the model underfit.
* Each column has 8.87%, 8.73% of unique codes, respectively.

But,
if we separate the alphabets from the alpha numeric code. i.e. H209 code now becomes a tuple ('H',209)
We see that
* 36.36 % times the adjacent alphabets  are same. e.g. H 209, H 111
* 48.761 % times the letter associated with adjacent symptoms are adjacent alphabetically
i.e. if the the alphabet is H in the first symptom/code, 48% of the times the next alphabet is either G or H or I
This signifies there is the a relation surely.

> We call this a 'Parent Child relation' where we hypothesize that 
> * ## For every alphanumeric coded symptom, the parent code is the alphabet and the child code is the number associated with it.
> * ## Each parent has a set of children and it is uniquely related to them 

E.g. In H209 H is the parent code and 209 is the child code.

There are 20 unique parent codes in the dataset and each parent has a different set of unique children
