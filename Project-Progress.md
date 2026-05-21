## Mermaid Diagram

The Mermaid Diagram below lists major milestones of the project, the date they were achieved, and a number for future reference. 

*Figure 1: Mermaid Diagram of Project Progress Milestones*
```mermaid
graph TD;
    A("(1) Began Project: 5/26/25")
    B("(2) Background Research: 6/2/25")
    C("(3) Created First Prompt: 6/2/25")
    D("(4) Refined Prompt: 6/9/25")
    E("(5) Created Unzip Script: 6/23/25")
    F("(6) Created Geolocation Counter Script: 6/23/25")
    G("(7) Restrict Tweets to English: 6/30/25")
    H("(8) Identified Missing Files: 7/7/25")
    I("(9) Created Inventory Script: 7/14/25")
    J("(10) Identified 3 Key Data Loss Cases: 7/21/25")
    K("(11) Completed Case 1 and 3: 8/4/25")
    L("(12) Completed Case 2: 8/11/25")
    M("(13) Recovered Original Dataset: 8/11/25")
    N("(14) Created Internal Test Set Labeling Instructions: 1/5/26")
    O("(15) Shifted Prompt Topic: 1/9/26")
    P("(16) Background Research: 1/9/26")
    Q("(17) Created First Prompt: 1/9/26")
    R("(18) Refined Prompt: 1/12/25")
    S("(19) Inventoried English Geolocated Tweets: 1/15/26")
    T("(20) Revised API Call Script: 1/20/26")
    U("(21) 2020 English Geolocated Ran by API: 1/21/26")
    V("(22) Updated Labeling Instructions and Labeled Data: 1/21/26")
    W("(23) Ran Labeling Set Through API: 1/22/26")
    X("(24) Inventoried English U.S. Geolocated Tweets: 2/1/26")
    Y("(25) Merged API Output and Rev. Geo Info for English U.S.: 2/27/26")
    Z("(26) Created Github Wiki: 3/26/26")
    A-->B;
    B-->C;
    C-->D;
    A-->E;
    E-->F;
    F-->G;
    G-->H;
    H-->J;
    J-->K;
    J-->L;
    H-->I;
    I-->M;
    K-->M;
    L-->M;
    D-->N;
    D-->O;
    O-->P;
    P-->Q;
    Q-->R;
    M-->S;
    R-->T;
    S-->T;
    T-->U;
    U-->X;
    X-->Y;
    R-->Z;
    N-->V;
    V-->W;
```
The main project is split into two branches. 

- Script Creation and Code (Left)
- Research, Documentation, and Testing (Right)

Within each branch, there may be additional subbranches that track certain tasks, such as the internal test set subbranch in the research, documentation, and testing branch. Nodes are attempted to be shown in sequential order and grouped by general category. Below is a short description of each node:

1. Began the project with reverse geolocation completed by another student. Began formulating ideas of how to extract information using prompting.
2. Began background research into NLP, current models that used social media posts with COVID-19, types of extraction already done.
3. Created first prompt with a variety of information to extract from the tweet's text.
4. Removed various extraction information from the prompt due to poor academic support and redundancy. 
5. Created unzipping script for the tweets stored in the .zip files. 
6. Created script to count the number of geolocated files we had, as the previous one was faulty, to create an inventory and check numbers.
7. Made the decision to restrict the tweets we would process to only English tweets. 
8. Identified first problems with the old dataset on Firebird, found a large number of missing hour files.
9. Created a script to inventory the entire dataset and compare it to the reverse geolocated numbers and GitHub repo summary .csv files.
10. Found 3 Cases where data could be recovered from varying additional datasets. 
11. Successfully restored all data for cases 1 and 3. 
12. Successfully restored all data for case 2.
13. Ran an updated inventory of the dataset and found to only be missing a few hundred files, therefore recovering the original dataset with minimal data loss. At this point, ran the unzipping script again to extract all geolocated tweets to a separate folder in an unzipped format.
14. Created a set of instructions for users to label chosen tweets for internal testing of the prompt. 
15. Shifted prompt topic focus from extract qualities to identifying COVID-19 on a scale format. 
16. Performed additional background research to support the new prompt topic.
17. Created the first draft of the prompt with the new topic. 
18. Refined the prompt using additional research and removing redundancies. 
19. Inventoried the English Geolocated Tweets to gain a better sense of cost for API calling.
20. Revised the API Call script using the new prompt and removed the unzipping dependency needed (to unzip the file and then process the jsons in the unzipped file) as it was no longer needed.
21. Ran all of the geolocated files for 2020 through the API and stored their output.
22. Updated the labeling instructions to reflect the new prompt and labeled data again to match the new format.
23. Ran the labeling set through the API for comparison with the labels. 
24. Inventoried the English geolocated tweets from the U.S. as we will be later processing only U.S. English Geolocated tweets instead of English Geolocated Tweets.
25. Merged the reverse geolocated informaton, api output, and file information into one csv for EDA.

## Next Steps

Projected next steps of this project include:
- Performing exploratory data analysis (EDA) on the output of the 2020 English geolocated tweets. 
- Additional labeling of the internal test set with multiple individuals.
- Comparison of the labeling set to the API output for accuracy. 

**see ...lab/resources/reports**
