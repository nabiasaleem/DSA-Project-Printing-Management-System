# DSA-Project-Printing-Management-System
// ============================================================
#include <iostream>                 // cout and cin
#include <string>                   // string
#include <limits>                   // used to clean wrong input
using namespace std;

// ------------------------------------------------------------
//  1. NORMAL ARRAYS : the three print types
// ------------------------------------------------------------
string typeName[3] = {"Pictures", "Stickers", "Normal Paper"};   // names of print types
int typeJobs[3]  = {0, 0, 0};       // how many jobs were printed of each type
int typePages[3] = {0, 0, 0};       // how many pages were printed of each type

// ------------------------------------------------------------
//  One print job (same node is used for the queue and the stack)
// ------------------------------------------------------------
struct Job {
    int id;                         // job number
    string user;                    // who gave the job
    int type;                       // 0 = Pictures, 1 = Stickers, 2 = Normal Paper
    int pages;                      // number of pages
    Job* next;                      // next node
};

// ------------------------------------------------------------
//  2. CIRCULAR LINKED LIST used as a QUEUE (waiting jobs)
//     rear->next points back to front
// ------------------------------------------------------------
Job* qFront = NULL;                 // job that will be printed first
Job* qRear = NULL;                  // newest waiting job

// ------------------------------------------------------------
//  3. STACK using linked list (printed jobs)
// ------------------------------------------------------------
Job* top = NULL;                    // last printed job is on top

// ------------------------------------------------------------
//  4. LINKED LIST of users
// ------------------------------------------------------------
struct User {
    string name;                    // user name
    int jobs;                       // jobs printed for this user
    int pages;                      // pages printed for this user
    User* next;                     // next user
};
User* userHead = NULL;              // first user in the list

int nextId = 1;                     // ID for the next job
string adminPassword = "admin123";  // admin password

// ------------------------------------------------------------
//  Small helper functions
// ------------------------------------------------------------
int readInt() {                     // reads a number safely
    int x;
    cin >> x;
    if (cin.fail()) {               // user typed letters
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        return -1;
    }
    return x;
}

int readPages() {                   // asks number of pages, returns -1 if wrong
    cout << "Enter number of pages: ";
    int p = readInt();
    if (p <= 0) {
        cout << "Invalid number of pages!" << endl;
        return -1;
    }
    return p;
}

void showJob(Job* j) {              // prints one job in one line
    cout << "Job ID: " << j->id << " | User: " << j->user
         << " | Type: " << typeName[j->type] << " | Pages: " << j->pages << endl;
}

// ------------------------------------------------------------
//  Linked list of users
// ------------------------------------------------------------
User* findUser(string name) {       // searches the user list
    User* cur = userHead;
    while (cur != NULL) {
        if (cur->name == name) return cur;
        cur = cur->next;
    }
    return NULL;                    // not found
}

void addUser(string name) {         // adds a new user at the start of the list
    if (findUser(name) != NULL) return;   // already in the list
    User* n = new User;
    n->name = name;
    n->jobs = 0;
    n->pages = 0;
    n->next = userHead;
    userHead = n;
}

// ------------------------------------------------------------
//  Queue (circular linked list) functions
// ------------------------------------------------------------
Job* findJob(int id) {              // searches a job in the queue
    if (qFront == NULL) return NULL;
    Job* cur = qFront;
    do {                            // do-while because the list is circular
        if (cur->id == id) return cur;
        cur = cur->next;
    } while (cur != qFront);
    return NULL;
}

// ---------------- USER : Add Print ----------------
void addPrint(string name, int t) {   // t = chosen print type
    int p = readPages();
    if (p == -1) return;

    Job* n = new Job;               // create a new job node
    n->id = nextId++;
    n->user = name;
    n->type = t;
    n->pages = p;

    if (qFront == NULL) {           // first job in the queue
        qFront = n;
        qRear = n;
        n->next = n;                // points to itself
    } else {                        // add at the rear
        n->next = qFront;           // new rear points to front
        qRear->next = n;            // old rear points to new node
        qRear = n;
    }
    cout << "Print job added. Your Job ID is " << n->id << endl;
}

// ---------------- USER : Remove Print ----------------
void removePrint(string name, int t) {
    if (qFront == NULL) {
        cout << "No jobs are waiting." << endl;
        return;
    }
    cout << "Enter Job ID to remove: ";
    int id = readInt();

    Job* prev = qRear;              // node before cur
    Job* cur = qFront;
    bool found = false;
    do {
        if (cur->id == id) {
            found = true;
            break;
        }
        prev = cur;
        cur = cur->next;
    } while (cur != qFront);

    if (!found) {
        cout << "Job not found (it may be printed already)." << endl;
        return;
    }
    if (cur->user != name) {        // a user can remove only his own job
        cout << "This job belongs to another user!" << endl;
        return;
    }
    if (cur->type != t) {           // job must be of the chosen print type
        cout << "This job is not in " << typeName[t] << "!" << endl;
        return;
    }

    if (cur == qFront && cur == qRear) {   // the only job
        qFront = NULL;
        qRear = NULL;
    } else {
        prev->next = cur->next;     // skip the removed node
        if (cur == qFront) qFront = cur->next;
        if (cur == qRear) qRear = prev;
    }
    delete cur;
    cout << "Job " << id << " removed." << endl;
}

// ---------------- USER : Update Print ----------------
void updatePrint(string name, int t) {
    if (qFront == NULL) {
        cout << "No jobs are waiting." << endl;
        return;
    }
    cout << "Enter Job ID to update: ";
    int id = readInt();
    Job* j = findJob(id);
    if (j == NULL) {
        cout << "Job not found (it may be printed already)." << endl;
        return;
    }
    if (j->user != name) {
        cout << "This job belongs to another user!" << endl;
        return;
    }
    if (j->type != t) {             // job must be of the chosen print type
        cout << "This job is not in " << typeName[t] << "!" << endl;
        return;
    }
    int p = readPages();
    if (p == -1) return;
    j->pages = p;                   // change the pages in the same node
    cout << "Job " << id << " updated." << endl;
}

// ---------------- USER : View my jobs ----------------
void showMyJobs(string name, int t) {
    if (qFront == NULL) {
        cout << "No jobs are waiting." << endl;
        return;
    }
    int count = 0;
    Job* cur = qFront;
    do {
        if (cur->user == name && cur->type == t) {
            showJob(cur);
            count++;
        }
        cur = cur->next;
    } while (cur != qFront);
    if (count == 0) cout << "You have no waiting " << typeName[t] << " jobs." << endl;
}

// ---------------- Printer : print the front job ----------------
void printNext() {
    if (qFront == NULL) {
        cout << "No jobs are waiting." << endl;
        return;
    }
    Job* j = qFront;                // job to print
    if (qFront == qRear) {          // only one job
        qFront = NULL;
        qRear = NULL;
    } else {
        qFront = qFront->next;      // move front forward
        qRear->next = qFront;       // keep the circle closed
    }

    cout << "Printing... ";
    showJob(j);

    typeJobs[j->type]++;            // update the array totals
    typePages[j->type] += j->pages;

    User* u = findUser(j->user);    // update the user totals
    if (u != NULL) {
        u->jobs++;
        u->pages += j->pages;
    }

    j->next = top;                  // push the same node on the stack
    top = j;
    cout << "Printing finished." << endl;
}

// ------------------------------------------------------------
//  Admin report functions
// ------------------------------------------------------------
void showPrinted() {                // stack: last printed job comes first
    if (top == NULL) {
        cout << "Nothing is printed yet." << endl;
        return;
    }
    cout << "--- Printed Jobs (latest first) ---" << endl;
    Job* cur = top;
    int jobs = 0, pages = 0;
    while (cur != NULL) {
        showJob(cur);
        jobs++;
        pages += cur->pages;
        cur = cur->next;
    }
    cout << "Total jobs printed : " << jobs << endl;
    cout << "Total pages printed: " << pages << endl;
}

void showByType() {                 // array report
    cout << "--- Report by Print Type ---" << endl;
    for (int i = 0; i < 3; i++) {
        cout << typeName[i] << " -> Jobs: " << typeJobs[i]
             << " | Pages: " << typePages[i] << endl;
    }
}

void showByUser() {                 // linked list report
    if (userHead == NULL) {
        cout << "No users yet." << endl;
        return;
    }
    cout << "--- Report by User ---" << endl;
    User* cur = userHead;
    while (cur != NULL) {
        cout << cur->name << " -> Jobs printed: " << cur->jobs
             << " | Pages printed: " << cur->pages << endl;
        cur = cur->next;
    }
}

void showWaiting() {                // queue: front to rear
    if (qFront == NULL) {
        cout << "No jobs are waiting." << endl;
        return;
    }
    cout << "--- Waiting Jobs (first to last) ---" << endl;
    int count = 0;
    Job* cur = qFront;
    do {
        showJob(cur);
        count++;
        cur = cur->next;
    } while (cur != qFront);
    cout << "Total waiting jobs: " << count << endl;
}

// ------------------------------------------------------------
//  Menus
// ------------------------------------------------------------
void adminMenu() {
    int choice;
    do {
        cout << "\n*** ADMIN MENU ***" << endl;
        cout << "1. Today's printed jobs" << endl;
        cout << "2. Report by print type" << endl;
        cout << "3. Report by user" << endl;
        cout << "4. Waiting jobs" << endl;
        cout << "5. Print next job" << endl;
        cout << "0. Logout" << endl;
        cout << "Enter your choice: ";
        choice = readInt();
        switch (choice) {
            case 1: showPrinted(); break;
            case 2: showByType(); break;
            case 3: showByUser(); break;
            case 4: showWaiting(); break;
            case 5: printNext(); break;
            case 0: cout << "Admin logged out." << endl; break;
            default: cout << "Invalid choice! Try again." << endl;
        }
    } while (choice != 0);
}

void typeMenu(string name, int t) {       // add, remove, update for ONE print type
    int choice;
    do {
        cout << "\n*** " << typeName[t] << " ***" << endl;
        cout << "1. Add print" << endl;
        cout << "2. Remove print" << endl;
        cout << "3. Update print" << endl;
        cout << "4. My waiting jobs" << endl;
        cout << "0. Back" << endl;
        cout << "Enter your choice: ";
        choice = readInt();
        switch (choice) {
            case 1: addPrint(name, t); break;
            case 2: removePrint(name, t); break;
            case 3: updatePrint(name, t); break;
            case 4: showMyJobs(name, t); break;
            case 0: break;
            default: cout << "Invalid choice! Try again." << endl;
        }
    } while (choice != 0);
}

void userMenu(string name) {              // user first chooses the print type
    int choice;
    do {
        cout << "\n*** USER MENU (" << name << ") ***" << endl;
        cout << "1. Pictures" << endl;
        cout << "2. Stickers" << endl;
        cout << "3. Normal Paper" << endl;
        cout << "0. Logout" << endl;
        cout << "Enter your choice: ";
        choice = readInt();
        switch (choice) {
            case 1: typeMenu(name, 0); break;
            case 2: typeMenu(name, 1); break;
            case 3: typeMenu(name, 2); break;
            case 0: cout << "User logged out." << endl; break;
            default: cout << "Invalid choice! Try again." << endl;
        }
    } while (choice != 0);
}

void adminLogin() {
    string pass;
    cout << "Enter admin password: ";
    cin >> pass;
    if (pass == adminPassword) adminMenu();
    else cout << "Wrong password!" << endl;
}

void userLogin() {
    string name;
    cout << "Enter your name (no spaces): ";
    cin >> name;
    addUser(name);                  // new users are added to the linked list
    userMenu(name);
}

// ------------------------------------------------------------
//  Free memory before exit
// ------------------------------------------------------------
void freeAll() {
    while (qFront != NULL) {        // free the waiting queue
        Job* t = qFront;
        if (qFront == qRear) {
            qFront = NULL;
            qRear = NULL;
        } else {
            qFront = qFront->next;
            qRear->next = qFront;
        }
        delete t;
    }
    while (top != NULL) {           // free the stack
        Job* t = top;
        top = top->next;
        delete t;
    }
    while (userHead != NULL) {      // free the user list
        User* t = userHead;
        userHead = userHead->next;
        delete t;
    }
}

// ============================================================
//  MAIN : login screen
// ============================================================
int main() {
    int choice;
    do {
        cout << "\n============================================" << endl;
        cout << "            PRINT SHOP SYSTEM" << endl;
        cout << "============================================" << endl;
        cout << "1. Admin Login" << endl;
        cout << "2. User Login" << endl;
        cout << "3. Exit" << endl;
        cout << "Enter your choice: ";
        choice = readInt();
        switch (choice) {
            case 1: adminLogin(); break;
            case 2: userLogin(); break;
            case 3: cout << "Goodbye!" << endl; break;
            default: cout << "Invalid choice! Try again." << endl;
        }
    } while (choice != 3);

    freeAll();
    return 0;
}
