```

    
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
90
91
92
93
94
95
96
97
98
99
100
101
102
103
104
105
106
107
108
109
110
111
112
113
114
115
116
117
118
119
120
121
122
123
124
125
126
127
128
129
130
131
132
133
134
135
136
137
138
139
140
141
142
143
144
145
146
147
148
149
150
151
152
153
154
155
156
157
158
159
160
161
162
163
164
165
166
167
168
169
170
171
172
173
174
175
176
177
178
179
180
181
182
183
184
185
186
187
188
189
190
191
192
193
194
195
196
197
198
199
200
201
202
203
204
205
206
207
208
209
210
211
212
213
214
215
216
217
218
219
220
221
222
223
224
225
226
227
228
229
230
231
232
233
234
235
236
237
238
239
240
241
242
243
244
245
246
247
248
249
250
251
252
253
254
255
256
257
258
259
260
261
262
263
264
265
266
http://127.0.0.1:5000/books/11/curriculum

{
  "data": [
    {
      "id": 9259, 
      "link": "http://readingtokids.org/Books/BookView.php?pag=3&bookID=00000318"
    }
  ]
}

http://127.0.0.1:5000/books/11/keywords

{
  "data": [
    {
      "id": 14, 
      "keyword": "picture book"
    }, 
    {
      "id": 16, 
      "keyword": "fiction"
    }, 
    {
      "id": 28, 
      "keyword": "multicultural"
    }, 
    {
      "id": 29, 
      "keyword": "biracial"
    }
  ]
}

http://127.0.0.1:5000/keywords

{
  "data": [
    {
      "id": 9, 
      "keyword": "Joe Louis"
    }, 
    {
      "id": 10, 
      "keyword": "sports"
    }, 
    {
      "id": 11, 
      "keyword": "biography"
    }, 
    ...
}

http://127.0.0.1:5000/keywords/9
{
  "data": {
    "id": 9, 
    "keyword": "Joe Louis"
  }
}

http://127.0.0.1:5000/curriculum

{
  "data": [
    {
      "id": 9258, 
      "link": "http://readingtokids.org/Books/BookView.php?pag=4&bookID=00000672"
    }, 
    {
      "id": 9259, 
      "link": "http://readingtokids.org/Books/BookView.php?pag=3&bookID=00000318"
    }, 
    {
      "id": 9260, 
      "link": "http://www.shopgpn.com/guides/rr/121.pdf"
    }, 
    ...
}

http://127.0.0.1:5000/curriculum/9258/books

{
  "data": [
    {
      "age_group": "K to 2nd", 
      "bbr_estore_link": "", 
      "biography_person": "", 
      "booklists": "", 
      "date_entered": "None", 
      "description": "Meet one smart chicken chaser. She can catch any chicken on her grandmother?s farm except one ? the elusive Miss Hen. In a hilarious battle of wits, the spirited narrator regales readers with her campaign to catch Miss Hen, but this chicken is ?fast as a mosquito buzzing and quick as a fleabite.? Our chicken chaser has her mind set on winning, until she discovers that sometimes it?s just as satisfying not to catch chickens as it is to catch them.", 
      "dra": "", 
      "google_book_preview": "", 
      "guided_reading_level": "", 
      "illustrator": "Shelley Jackson", 
      "interest_level": "", 
      "lexile": "620", 
      "out_of_print": false, 
      "pages": "40", 
      "parent_publisher": "Macmillan", 
      "picture": "/chickenchasingqueenoflamarcounty.jpg", 
      "publish_date": "2007-03-01", 
      "publisher": "Farrar, Straus and Giroux", 
      "reading_grade_level": "", 
      "reading_room": true, 
      "series": "", 
      "title": "Chicken Chasing Queen of Lamar County", 
      "type": "realistic fiction"
    }
  ]
}

http://127.0.0.1:5000/curriculum/9258

{
  "data": {
    "id": 9258, 
    "link": "http://readingtokids.org/Books/BookView.php?pag=4&bookID=00000672"
  }
}

http://127.0.0.1:5000/books
** If no query string params returns all books

{
  "data": [
    {
      "age_group": "3rd to 5th", 
      "bbr_estore_link": "", 
      "biography_person": "", 
      "booklists": "", 
      "date_entered": "None", 
      "description": "In 1921, thirteen-year-old Celeste leaves North Carolina to stay with her glamorous Aunt Valentina in Harlem, New York, where she discovers the vibrant Harlem Renaissance in full swing, even though her aunt's life is not exactly what she was led to believe. From Youngmindslibrary", 
      "dra": "", 
      "google_book_preview": "", 
      "guided_reading_level": "X", 
      "id": 1, 
      "illustrator": "", 
      "interest_level": "", 
      "lexile": "780", 
      "out_of_print": false, 
      "pages": "288", 
      "parent_publisher": "Hatchette Books", 
      "picture": "/CelestesHarlemRenaissance.jpg", 
      "publish_date": "None", 
      "publisher": "Little, Brown Young Readers", 
      "reading_grade_level": "", 
      "reading_room": true, 
      "series": "", 
      "title": "Celeste's Harlem Renaissance", 
      "type": "realistic fiction"
    }, 
    ...
}


http://127.0.0.1:5000/books?page=7


** returns by default page size of 48


http://127.0.0.1:5000/books?page=7&page_size=50

** returns page 7 with page size 50



http://127.0.0.1:5000/books/1
{
  "data": {
    "age_group": "3rd to 5th", 
    "bbr_estore_link": "", 
    "biography_person": "", 
    "booklists": "", 
    "date_entered": "None", 
    "description": "In 1921, thirteen-year-old Celeste leaves North Carolina to stay with her glamorous Aunt Valentina in Harlem, New York, where she discovers the vibrant Harlem Renaissance in full swing, even though her aunt's life is not exactly what she was led to believe. From Youngmindslibrary", 
    "dra": "", 
    "google_book_preview": "", 
    "guided_reading_level": "X", 
    "id": 1, 
    "illustrator": "", 
    "interest_level": "", 
    "lexile": "780", 
    "out_of_print": false, 
    "pages": "288", 
    "parent_publisher": "Hatchette Books", 
    "picture": "/CelestesHarlemRenaissance.jpg", 
    "publish_date": "None", 
    "publisher": "Little, Brown Young Readers", 
    "reading_grade_level": "", 
    "reading_room": true, 
    "series": "", 
    "title": "Celeste's Harlem Renaissance", 
    "type": "realistic fiction"
  }
}

http://127.0.0.1:5000/articles

{
  "data": [
    {
      "academic_journal": false, 
      "article_link": null, 
      "authors": "Tatum, Alfred W.", 
      "book": true, 
      "description": null, 
      "id": 1, 
      "picture": "/readingfortheirlife_1.jpg", 
      "publisher_journal": "Heinemann", 
      "subject": null, 
      "summary_link": "http://www.amazon.com/gp/product/0325026793?ie=UTF8&tag=brownbabyreads-20&linkCode=as2&camp=1789&creative=9325&creativeASIN=0325026793", 
      "title": "Reading for Their Life: (Re)Building the Textual Lineages of African American Adolescent Males", 
      "volume_page": "", 
      "year": 2009
    }, 
    {
      "academic_journal": false, 
      "article_link": null, 
      "authors": "Tatum, Alfred W.", 
      "book": true, 
      "description": null, 
      "id": 2, 
      "picture": "/teachingreadingtoafammales.jpg", 
      "publisher_journal": "Stenhouse", 
      "subject": null, 
      "summary_link": "http://www.amazon.com/gp/product/1571103937?ie=UTF8&tag=brownbabyreads-20&linkCode=as2&camp=1789&creative=9325&creativeASIN=1571103937", 
      "title": "Teaching Reading to Black Adolescent Males: Closing the Achievement Gap", 
      "volume_page": "", 
      "year": 2005
    },
...



http://127.0.0.1:5000/articles/1

{
  "data": {
    "academic_journal": false, 
    "article_link": null, 
    "authors": "Tatum, Alfred W.", 
    "book": true, 
    "description": null, 
    "id": 1, 
    "picture": "/readingfortheirlife_1.jpg", 
    "publisher_journal": "Heinemann", 
    "subject": null, 
    "summary_link": "http://www.amazon.com/gp/product/0325026793?ie=UTF8&tag=brownbabyreads-20&linkCode=as2&camp=1789&creative=9325&creativeASIN=0325026793", 
    "title": "Reading for Their Life: (Re)Building the Textual Lineages of African American Adolescent Males", 
    "volume_page": "", 
    "year": 2009
  }
}


/book/create

authors: <comma seperated list of authors>
keywords: <comma separated list of keywords>
curriculum: <comma separated list of curriculum links>
out_of_print: Boolean
reading_room: Boolean
published_date: Date formatted string with zero-padded integers i.e. '01/01/2015'. The endpoint is currently reliant on this format with '/' dividers
date_entered: Date formatted string with zero-padded integers i.e. '01/01/2015'. The endpoint is currently reliant on this format with '/' dividers
```