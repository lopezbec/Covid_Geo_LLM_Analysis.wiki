Figure 1: Mermaid Diagram of Project Progress Milestones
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
 The Mermaid Diagram above lists major milestones of the project, the date they were achieved, and a number for future reference. The main project is split into two branches. 

- Script Creation and Code (Left)
- Research, Documentation, and Testing (Right)

Within each branch, there may be additional subbranches that track certain tasks, such as the internal test set subbranch in the research, documentation, and testing branch. Nodes are attempted to be shown in sequential order and grouped by general category. Below is a short description of each node:

1. helelo
