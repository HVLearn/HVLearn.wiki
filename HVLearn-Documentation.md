Welcome to the HVLearn wiki! In this page, you will find information about our project including how to install, compile, run, using our framework and examples. 

## Getting started
### Setting up HVLearn
HVLearn is written in java and c. Here is list of required dependencies, along with instructions if you are on Debian-based distributions. 
1. <a href="https://maven.apache.org/">Apache Maven Project</a>. HVLearn is mainly implemented in java and use Maven as software manager to compile and run. To install maven, please do:
<pre>$ sudo apt-get install maven</pre>
2. <a href="https://www.gnutls.org/">GnuTLS</a>. By default HVLearn uses GnuTLS to generate SSL certificate for testing.
<pre>$ sudo apt-get install gnutls-bin libgnutls-dev</pre>

### Understand project structure
The project contains 3 main folders (modules). <br />
<pre>
.
├── dfa_diff
├── dfa_learner
│   ├── build-tools
│   ├── core
│   │   └── src/main/java/org/learner/core
│   ├── example-inputs
│   ├── learners
│   │   └── src/main/java/org/learner/learners
│   └── tools
│       └── src/main/java/org/learner/tools
└── ssl
    ├── gnutls
    └── utils
</pre>
<b>dfa_learner</b> is maven java project, which is our implementation for inferring a DFA from given certificate identifier and SSL/TLS implementations. The module is working with SUL (system under learning), in this case SSL/TLS implementation in folder named "ssl". 
* Output inferred DFAs
* Regular expression to DFA
* DFA Equivalence test

<b>dfa_diff</b> is written by python. This provides useful tools i.e.,
* List all minimum accepted strings from a DFA

<b>ssl</b> is written in c. This folder contains an example implementation of SSL/TLS which is to be learned by HVLearn. We use GnuTLS as an example for using our framework.

## Adding a new SUL
## DFA compare and equivalence test     
