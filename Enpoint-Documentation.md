```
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