#include<iostream>
#include <string>
using namespace std;

class LinkedStack;
class LinkedQueue;

struct Book
{
    int bookId;
    string title, author;
    Book *next;

};

struct StackNode
{
        Book *data;
        StackNode *next;
};

//Linked Stack for recent book
class LinkedStack
{
        private:
        StackNode *top;
        public:
        LinkedStack()
        {
                top=NULL;
        }
        int empty()
        {
                if(top==NULL)
                        return 1;
                else
                        return 0;
        }

        void push(Book *book)
        {
                StackNode *temp= new StackNode;
                temp->data=book;
                
                if(top==NULL)
                {
                        top=temp;
                        temp->next=NULL;
                }
                else
                {
                        temp->next=top;
                        top=temp;
                }
        }

        void pop()
        {
                if(!empty())
                {
                        StackNode *temp=top;
                        top=top->next;
                        delete temp;
                }
                else
                {
                        cout<<"Stack is empty.\n";
                        exit(0);
                }
        }

        void displayRecentBook()
        {
                if(!empty())
                {
        
                        StackNode *temp = top;

                        cout<<"\n========== Recently Added Books (Newest First) ==========\n";
                        while(temp!=NULL)
                        {
                                cout<<"\nBook ID: "<<temp->data->bookId<<endl;
                                cout<<"Title: "<<temp->data->title<<endl;
                                cout<<"Author: "<<temp->data->author<<endl;
                                temp=temp->next;
                        }
                        
                }
                else
                {
                        cout<<"No recent books. \n";
                }
        }

        void remove(Book* book)
        {
                StackNode *curr = top;
                StackNode *prev = NULL;

                while (curr != NULL)
                {
                        if (curr->data == book)
                        {
                                if (prev == NULL)
                                        top = curr->next;
                                else
                                        prev->next = curr->next;

                                delete curr;
                                return;
                        }
                        prev = curr;
                        curr = curr->next;
                }
        }
};

struct QueueNode
{
        int memberID;
        string mem_name;
        int bookID;
        QueueNode *next;
};

//Linked Queue for book reservations
class LinkedQueue
{
        private:
        QueueNode *front; 
        QueueNode *rear;
        public:
        LinkedQueue()
        {
                front=NULL;
                rear=NULL;
        }

        int empty()
        {
                if(front==NULL)
                        return 1;
                else
                        return 0;
        }

        void append(int ID, string name, int bID)
        {
                if(rear!=NULL)
                {
                        rear->next=new QueueNode;
                        rear=rear->next;
                        rear->memberID=ID;
                        rear->mem_name=name;
                        rear->bookID=bID;
                        rear->next=NULL;
                }else
                {
                        front = rear = new QueueNode;
                        rear->memberID=ID;
                        rear->mem_name=name;
                        rear->bookID=bID;
                        rear->next=NULL;
                }
        }

        void serve()
        {
                if(!empty())
                {
                        QueueNode *temp=front;
                        cout<<"\nProcessing Reservation: \n";
                        cout<<"Member Name: "<<temp->mem_name<<endl;
                        cout<<"Member ID: "<<temp->memberID<<endl;
                        cout<<"Book ID: "<<temp->bookID<<endl;
                        front=front->next;
                        temp->next=NULL;
                        delete temp;

                        if(front==NULL)
                        {
                                rear=NULL;
                        }
                }else
                {
                        cout<<"No reservation.\n";
                        
                }
        }

        void displayReservations()
        {
                if(front==NULL)
                {
                        cout<<"No pending reservation.\n";
                        return;
                }else
                {
                        QueueNode *temp=front;
                        cout<<"\n========Book Reservations (First Come First Serve)========"<<endl;
                        while(temp!=NULL)

                        {
                                cout<<"Member Name: "<<temp->mem_name<<endl;
                                cout<<"Member ID: "<<temp->memberID<<endl;
                                cout<<"Book ID: "<<temp->bookID<<endl;
                                temp=temp->next;
                        }
                }
        }
};

class Library
{
    private:
        Book *head, *temp;
        LinkedStack recentBooks;
        LinkedQueue bookReserve;
    public:
        Library()
        {
                head=NULL;
        }
        
        void addBook()
        {
                Book* newBook = new Book;
                cout<<"\n=================== Adding a New Book =================== "<<endl;
                cout<<"Enter Book ID : ";
                cin>>newBook->bookId;
                cin.ignore();

                Book* temp = head;
                while(temp!=NULL)
                {
                        if(temp->bookId==newBook->bookId)
                                {
                                        cout<<"This Book ID have been used ! Try another ID !\n";
                                        delete newBook;
                                        return;
                                }
                                temp=temp->next;
                }
                               
                                        cout<<"Enter Book Title : ";
                                        getline(cin,newBook->title);
                                        

                                        cout<<"Enter Author Name : ";
                                        getline(cin,newBook->author);
                                        
                                        newBook->next=NULL;
                                        
                                        if(head == NULL)
                                        {
                                                head = newBook;
                                        }
                                        else
                                        {
                                                Book* temp=head;
                                                while(temp->next != NULL)
                                                        temp = temp->next;
                                                temp->next = newBook;
                                        }
                                        recentBooks.push(newBook);
                                        cout<<"New book added ! \n";

        }
                      

        void reserveBook()
        {
                int choice;

                do
                {
                cout << "\n==========================================================";
                cout << "\n\t\t  Reservation System";
                cout << "\n==========================================================" << endl;
                cout << "1. Make a New Reservation" << endl;
                cout << "2. View All Reservations" << endl;
                cout << "3. Process Next Reservation" << endl;
                cout << "4. Back to Main Menu" << endl;
                cout << "\nEnter your choice: ";
                cin >> choice;

                if (choice == 1)
                {
                        int memberID, bookID;
                        string name;
                        cout << "\n=================== Make A Reservation ===================" << endl;
                        cout << "Enter Member ID: ";
                        cin >> memberID;
                        cin.ignore();
                        cout << "Enter Member Name: ";
                        getline(cin, name);
                        cout << "Enter Book ID to reserve: ";
                        cin >> bookID;

                        bookReserve.append(memberID, name, bookID);
                }
                else if (choice == 2)
                {
                        bookReserve.displayReservations();
                }
                else if (choice == 3)
                {
                        bookReserve.serve();
                }
                else if (choice == 4)
                {
                        cout << "\nReturning to main menu..." << endl;
                }
                else
                {
                        cout << "\nInvalid choice! Please enter 1-4.\n";  // FIXED: 1-4
                }

                } while (choice != 4);
        }
        

        void upadateBook()
        {
                if (head == NULL)
                {
                    cout << "There is no book listed.\n";
                    return;
                }

                int id, edit;
                cout << "Enter Book ID to edit : ";
                cin >> id;

                
                Book* temp = head;
                while (temp != NULL && temp->bookId != id)
                {
                    temp = temp->next;
                }

                if (temp == NULL)
                {
                    cout << "Book ID not found!\n";
                    return;
                }

                cout << "\n1. Book ID";
                cout << "\n2. Book Title";
                cout << "\n3. Author Name";
                cout << "\n4. Exit";
                cout << "\nEnter details to edit : ";
                cin >> edit;
                cin.ignore();

                switch (edit)
                {
                    case 1:
                    {
                        int newId;
                        cout << "Previous Book ID : " << temp->bookId << endl;
                        cout << "New Book ID : ";
                        cin >> newId;

                        
                        Book* check = head;
                        while (check != NULL)
                        {
                            if (check->bookId == newId && check != temp)
                            {
                                cout << "This Book ID has been used! Try another ID!\n";
                                return;
                            }
                            check = check->next;
                        }

                        temp->bookId = newId;
                        cout << "Book ID updated successfully!\n";
                        break;
                    }

                    case 2:
                    {
                        cout << "Previous Book Title : " << temp->title << endl;
                        cout << "New Book Title : ";
                        getline(cin, temp->title);
                        cout << "Book Title updated successfully!\n";
                        break;
                    }

                    case 3:
                    {
                        cout << "Previous Author Name : " << temp->author << endl;
                        cout << "New Author Name : ";
                        getline(cin, temp->author);
                        cout << "Author Name updated successfully!\n";
                        break;
                    }

                    case 4:
                        cout << "Exit successfully.\n";
                        return;

                    default:
                        cout << "Invalid choice!\n";
                }
        }


        void deleteBook()
        {
                if (head == NULL)
                {
                        cout<<"Library is empty!\n";
                        return;
                }

                int id;
                cout<<"Enter Book ID to delete: ";
                cin>>id;

                Book *temp=head;
                Book *prev=NULL;

                while (temp != NULL && temp->bookId != id)
                {
                        prev = temp;
                        temp = temp->next;
                }

                if (temp == NULL)
                {
                        cout<<"Book ID not Found!\n";
                        return;
                }

                if (prev == NULL)
                        head = temp->next;
                else
                        prev->next = temp->next;

                cout<<"Deleted Book: "<<temp->title<<endl;
                recentBooks.remove(temp);
                delete temp;
                cout<<"=============== Book deleted successfully ================\n";
        }

        void displayBook()
        {
                int choice;
                cout<<"\n1. Show Recent Book"<<endl;
                cout<<"2. Sort Book by Title"<<endl;
                cout<<"Enter your choice: ";
                cin>>choice;

                if (choice == 1)
                {
                        recentBooks.displayRecentBook();
                } else if (choice == 2)
                {
                        sortByTitle();
                        if(head == NULL)
                        {
                                cout << "No books available.\n";
                                return;
                        }

                        Book *temp = head;
                        cout << "\n===================== Library Books ======================" << endl;

                        while(temp != NULL)
                        {
                                cout << "Book ID: " << temp->bookId << endl;
                                cout << "Title: " << temp->title << endl;
                                cout << "Author: " << temp->author << endl;
                                cout << "----------------------------------------------------------\n";
                                temp = temp->next;
                        }
                } else
                {
                        cout<<"\nInvalid Choice!";
                }
        }

        void searchBook()
        {
            int id;
            cout<<"Enter Book ID to search: ";
            cin>>id;
            
            Book *temp=head;
            
            while(temp!=NULL)
            {
                if(temp->bookId == id)
                {
                    cout<<"Book Found! "<<endl;
                    cout<<"\nTitle: "<<temp->title<<"\nAuthor: "<<temp->author<<endl;
                    return;
                }
                temp = temp->next;
            }
            cout<<"Book Not Found!"<<endl;
        }

        void sortByTitle()
        {
                if (head == NULL || head->next == NULL)
                        return;

                Book *i, *j;

                for (i = head; i->next != NULL; i = i->next)
                {
                        Book *min = i;

                        for (j = i->next; j != NULL; j = j->next)
                        {
                        if (j->title < min->title)
                        {
                                min = j;
                        }
                        }

                        if (min != i)
                        {
                        int tempId = i->bookId;
                        string tempTitle = i->title;
                        string tempAuthor = i->author;

                        i->bookId = min->bookId;
                        i->title = min->title;
                        i->author = min->author;

                        min->bookId = tempId;
                        min->title = tempTitle;
                        min->author = tempAuthor;
                        }
                }

                cout << "Books sorted by title successfully.\n";
        }

};

int main()
{
    Library lib;
    
    int choice;

    do {
        cout << "\n==========================================================";
        cout << "\n\t\tLibrary Management System";
        cout << "\n==========================================================";
        cout << "\n1. Add Book";
        cout << "\n2. Update Book";
        cout << "\n3. Delete Book";
        cout << "\n4. Display Book";
        cout << "\n5. Search Book";
        cout << "\n6. Reservation System";
        cout << "\n7. Exit";
        cout << "\n==========================================================";
        cout << "\nEnter your choice (1-7): ";
        cin >> choice;

        switch (choice)
        {
            case 1: lib.addBook(); break;
            case 2: lib.upadateBook(); break;
            case 3: lib.deleteBook(); break;
            case 4: lib.displayBook(); break;
            case 5: lib.searchBook(); break;
            case 6: lib.reserveBook(); break;
            case 7: cout << "\nExiting program. Goodbye!\n"; break;
            default: cout << "Invalid choice!\n";
        }
        
    } while (choice != 7);

    return 0;
}
