Create a node module which can be exported, for Linked List of Javascript objects which contains the algorithms of

1. traversal(traversal of the linked list from head to tail),
2. Poping an item from the list(Return last node from the linked list as well delete the last node from the list),
3. Pushing an item to the list(Add data to the end of linked list),
4. Reversing the given list(return reversed linked list),
5. Removing the node with given data(Remove data from the linked list and return true if exists and removed, otherwise false).

The Node Modules can be used as follows:

	var LL = require('./linked-list');
	var linkedList = new LL.LinkedList();

	linkedList.push({
			name: 'John',
			birthyear: 1981
	});
	linkedList.push({
			name: 'Pavlo',
			birthyear: 2000
	});
	linkedList.push({
			name: 'Garry',
			birthyear: 1989
	});
	linkedList.push({
			name: 'Derek',
			birthyear: 1990
	});
	linkedList.push({
			name: 'Ivan',
			birthyear: 1966
	});

	console.log(linkedList.pop()); // { name: 'Ivan', birthyear: 1966 }

	console.log(linkedList.traverse()) // [{ name: 'John', birthyear: 1981 }, { name: 'Pavlo', birthyear: 2000 }, { name: 'Garry', birthyear: 1989 }, { name: 'Derek', birthyear: 1990 }]

	console.log(linkedList.pop()); // { name: 'Derek', birthyear: 1990 }

	linkedList.push({
			name: 'Hello',
			birthyear: 1967
	});
	console.log(linkedList.reverse()); // [{ name: 'Hello', birthyear: 1967 }, { name: 'Garry', birthyear: 1989 }, { name: 'Pavlo', birthyear: 2000 }, { name: 'John', birthyear: 1981 }]
	console.log(linkedList.remove({
			name: 'Garry',
			birthyear: 1989
	})); // true
	console.log(linkedList.remove({
			name: 'Garry',
			birthyear: 1989

	})); // false
