## INTEGER_LIST_DATA_STRUCTURE
this is a basic implementation of a dynamic‑array‑based integer data structure

## function documentation
## constructor and de-constructor
	IntegerList();
	IntegerList(const IntegerList& copy);
	IntegerList& operator=(const IntegerList& other);
	~IntegerList();

## edit the values within the data structure
	void push_back(int value);
	int pop_back();
	void push_front(int value);
	int pop_front();
	void clear();
	void set(int index, int value);


## getters
	int length() const;
	int get(int index) const;

## overloading
	int& operator[](int index);
	const int& operator[](int index) const;
