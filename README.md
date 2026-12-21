# CS3_Mod8_Journal
Repo for storing finished projects and documenting any lessons. Will be private some time after course.

# Reflection

# What was the problem you were solving in the projects for this course?
- The problem solved in the course was using various techniques to manage formatted and sometimes unformatted data and store them in a way that was efficient to search even when the dataset became larger.

# How did you approach the problem? Consider why data structures are important to understand.
- The solution was to use basic data types in a more complex way to logically organize the data to speed up searching while balancing it with how long it takes to orgainize the data. The methods involved turning vectors, structs, and classes in to linked lists, hash tables, and even a binary search tree. These more complex techniques were designed to use mathematcial logic to skip large portions of data that would not match while also allowing the data to be stored in a manner that could be flexible as it grows as well.

# How did you overcome any roadblocks you encountered while going through the activities or project?
- The best source of fixes were the videos and the zybooks examples. I also went through some of the previous courses I had completed to refresh my memory with how to do input handling, looping with complex vectors, and file io for CSVs.

# How has your work on this project expanded your approach to designing software and developing programs?
- The biggest change was to analyze the overall cost of functions and loops used in my programs with how much additional workload they introduce while running. Having to manally recreate a binary search tree setup while also parsing a mostly structured csv file was a challenge but once it was fully implemented it has scalability for if the input csv file is larger than the final input file that was given (in the range of thousands or hundred thousands etc.) I hope to eventually work on a custom rendering engine so having a more efficient way to track objects is also nice and the explinations on linked lists will also help a bunch.

# How has your work on this project evolved the way you write programs that are maintainable, readable, and adaptable?
- Outside of the requirement for not using a header file to help organize code, I will likely continue to use the code from the assignments for creating an efficient parser of various files as prevoiusly I would often just use a nested for loop because it works. However with using the graphs on how fast some of the nested for/while loops can quickly bog down execution doing the extra work to convert it into a bst using linked lists can help keep the program from taking all day to run.


# Project One Analysis:

 The advantages of vectors are that they are easy to use and quick on a small scale solution. As the vector size grows and the elements in the vector grows accessing each element will start to increase the runtime of the software depending on the nesting of the loops needed to access each element for testing as a disadvantage. 

 For hashtables they utilize the comparison for the remainder of the key and search value to identify if a key is present or not. It requires a lot more setup and utilization but for larger datasets it allows skipping significant portions of data that would not match by following mathematical logical comparisons on remainders. 
With a binary search tree the parsing the data can be improved again by organizing the keys stored by adding left, right, and previous node information to the data structures or classes used. The advantage to using a binary search tree is that significantly large datasets can be reduced to several binary comparisons to determine if a key is present or not. The downsides to using one is that they require a complex linked list object to be created that is aware of its left and right values and several supportive functions for the linked list to reorganize itself to keep its balance and to ensure it is in the correct order which requires adjusting each node periodically to ensure it is correct.

 I would recommend for this use case to use a binary search tree implementation as a massive vector of vectors would lead to a significant increase in runtime with the necessity of nested loops causing the cost to go into exponential territory. The reason to pick a binary search tree over using hashing tables is the ability to print in an ordered manner is easier that parsing through all the hashes. A hash table can have keys in unusual locations if the bucket contained data for another key when it was inserted causing it to be placed in another location making printing sorted require additional checks to resort the data.

# Project Two sort and print code:
// I used a binary search tree implementation so the necessary code for printing out the data so the code for this will be the struct, class, and inOrder/InOrder functions

// course Object used to store course information
struct Course
{
    string courseId; // unique identifier
    string courseTitle;
    vector<string> coursePrerequisites;
};

// Object used for Binary Search tree functions
struct Node
{
    Course course;
    Node *left;
    Node *right;

    // default constructor
    Node()
    {
        left = nullptr;
        right = nullptr;
    }
    // initialize with a course
    Node(Course aCourse) :
        Node()
        {
            course = aCourse;
        }
};

// Binary Search Tree class definition
class BinarySearchTree
{
private:
    Node* root;
    void addNode(Node* node, Course course);
    void inOrder(Node* node);
    Node* removeNode(Node* node, string courseId);

public:
    BinarySearchTree();
    virtual ~BinarySearchTree();
    void InOrder();
    void Insert(Course course);
    void Remove(string courseId);
    Course Search(string courseId);
};

// Binary Search Tree in order
void BinarySearchTree::InOrder()
{
    this->inOrder(root);
}

// Binary Search Tree Parse in Order
void BinarySearchTree::inOrder(Node* node)
{
    if (node != nullptr)
    {
        inOrder(node->left);
        cout << node->course.courseId << ", " << node->course.courseTitle << endl;
        inOrder(node->right);
    }
}

// Print all loaded courses
void printCourseList(BinarySearchTree* inputBst)
{
    inputBst->InOrder();
    cout << "\n";
}
