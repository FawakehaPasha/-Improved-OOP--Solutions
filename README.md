#include <iostream>
using namespace std;

class ReadingMaterials{
	
	public: 
	
	string title;
	string author;
	int ID;
	
	ReadingMaterials(string t, string a, int i){
		title=t;
		author=a;
		ID=i;
	}
	
	virtual void Display(){
		cout<<"Title: "<<title<<endl;
		cout<<"Author: "<<author<<endl;
		cout<<"ID: "<<ID<<endl;
	}
};

class Book: public ReadingMaterials
{
	public:
		
	int pages;
	string genre;
	
	Book(string t, string a, int i, int p,string g): ReadingMaterials(t,a,i){
		pages=p;
		genre=g;
	}
	
	virtual void Display()override{
		ReadingMaterials::Display();
		cout<<"Pages: "<<pages<<endl;
		cout<<"Genre: "<<genre<<endl;
		cout<<"-------------------------------------"<<endl;
	}
	
};

class Magazine: public ReadingMaterials{
	public:
		
	int issue_number;
	string month_of_publication;
	
	Magazine(string t, string a, int i, int is, string m):ReadingMaterials(t,a,i){
		issue_number=is;
		month_of_publication=m;
	}
	
	virtual void Display()override{
		ReadingMaterials::Display();
		cout<<"Issue_Number: "<<issue_number<<endl;
		cout<<"Month_of_Publication: "<<month_of_publication<<endl;
		cout<<"-------------------------------------"<<endl;
	}
};

class AudioBook: public ReadingMaterials{
	public:
	
	int duration;
	string narrator_name;
	
	AudioBook(string t, string a, int i, int d, string n):ReadingMaterials(t,a,i){
		duration=d;
		narrator_name=n;
	}
	
	virtual void Display()override{
		ReadingMaterials::Display();
		cout<<"Duration: "<<duration<<" minutes"<<endl;
		cout<<"Narrator_Name: "<<narrator_name<<endl;
		cout<<"-------------------------------------"<<endl;
	}
};

int main(){
	
	Book b1("'The Dragon's Heir'","-Elara Nightwind-",101,520,"-Epic Fantasy-");
	Book b2("'The Crystal Mage'","-Lyra Moonfall-",103,389,"-High Fantasy-");
	Magazine m1("'Mystic Realms Monthly'","-Arcane Publishing Guild-",201,45,"-March 2026-");
	Magazine m2("'Enchanted Worlds Chronicle'","-Silver Tower Press-",203,12,"-February 2026-");
	AudioBook a1("'Crown of the Fallen Phoenix'","-Seraphina Dawnstar-",302,840,"-Orion Vale-");
	AudioBook a2("'The Whispering Forest'","-Thalion Greenhart-",303,610,"-Celeste Ember-");
	
	b1.Display();
	b2.Display();
	m1.Display();
	m2.Display();
	a1.Display();
	a2.Display();
	
	return 0;
}
