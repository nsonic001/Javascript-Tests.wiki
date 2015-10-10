Create a web based node app, which exposes following APIs endpoints for using the link list functionalities.

1. Create : To create a link list.
2. Push: add object to end of existing link list.
3. Pop: remove last object of the given link list.
4. Remove: Delete the provided object form the given link list, if it exisits.
5. List: show the complete link list.
6. Reverse : show the linklist in reverse order.(the Tail becomes new head, and Head becomes new tail)



The Node app APIs can be used as follows:

POST /api/create/
request body JSON
{name: 'John', birthyear: 1981}
response
	{meta:{ id:101, length:1}, object:[{ id:1, name: 'John', birthyear: 1981, next:null }]}

GET /api/list/101
response
	{meta:{ id:101, length:1}, object:[{ id:1, name: 'John', birthyear: 1981, next:null }]}

PUT /api/push/101/
request body JSON
{ name: 'Doe', birthyear: 1982 }
response
	{meta:{ id:101, length:2}, object:[{ id:1, name: 'John', birthyear: 1981, next:2 }, { id:2, name: 'Doe', birthyear: 1982, next:null }]}

PUT /api/push/101/
request body JSON
{ name: 'Lorem', birthyear: 1912 }
response
	{meta:{ id:101, length:3}, object:[{ id:1, name: 'John', birthyear: 1981, next:2 }, { id:2, name: 'Doe', birthyear: 1982, next:3 },{ id:3, name: 'Lorem', birthyear: 1912, next:null }]}

GET /api/pop/101/
response
	{ id:3, name: 'Lorem', birthyear: 1912, next:null }

GET /api/list/101
response
	{meta:{ id:101, length:2}, object:[{ id:1, name: 'John', birthyear: 1981, next:2 }, { id:2, name: 'Doe', birthyear: 1982, next:null }]}

DELETE /api/remove/101
request body JSON
{ name: 'John', birthyear: 1981 }
response
	{meta:{ id:101, length:1}, object:[ { id:2, name: 'Doe', birthyear: 1982, next:null }]}

PUT /api/push/101/
request body JSON
{ name: 'Ipsum', birthyear: 1882 }
response
	{meta:{ id:101, length:2}, object:[{ id:2, name: 'Doe', birthyear: 1982, next:3 }, { id:3, name: 'Ipsum', birthyear: 1882, next:null }]}

PUT /api/push/101/
request body JSON
{ name: 'Suma', birthyear: 1921 }
response
	{meta:{ id:101, length:3}, object:[{ id:2, name: 'Doe', birthyear: 1982, next:3 }, { id:3, name: 'Ipsum', birthyear: 1882, next:4 }, { id:4, name: 'Suma', birthyear: 1921, next:null }]}

GET /api/list/101
response
	{meta:{ id:101, length:3}, object:[{ id:2, name: 'Doe', birthyear: 1982, next:3 }, { id:3, name: 'Ipsum', birthyear: 1882, next:4 }, { id:4, name: 'Suma', birthyear: 1921, next:null }]}