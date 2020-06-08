## Explore repo - slide 5
- create jiali0411/Github_intro repo
- create Rscript folder with README.md
- drop plot.R into Rscript
- add codes 
```R
# Simple Horizontal Bar Plot with Added Labels
counts <- table(mtcars$gear)
barplot(counts, main="Car Distribution", horiz=TRUE,
  names.arg=c("3 Gears", "4 Gears", "5 Gears"))
```
- commit changes
- delete a file, for example delete README.md
- revert to before adding the R codes

## Wiki page - slide 6
- create a new page: tutorial
- create a link [[tutorial update]]
- go to tutorial, add a line: today is Tuesday. 
- delete tutorial update
- search wiki

## wiki markdown - slide 9
**Headers**   
# Header1 with \#
## Header2 with \##
### Header3 with \###

**List**
- first list with - 
* second list with * 
+ third list with + 

**Links**

[qiime tutorial](https://docs.qiime2.org/2020.2/tutorials/moving-pictures/)

**Bold and italic**   

**bold text**

_italic text_

**Code syntax**  
In line codes can be this way `in line codes`

```bash
# This is bash scripts
for file in a_directory/*txt
do
head -2 $file
done
```
```python
# This is python codes
a_list = [1,2,3,4,5]
for number in a_list:
    print(number)
```

**Line breaks**    
This is first line.
This is second line.

This is second line.  
This is third line.

**Images**

A logo ![](https://www.google.com/url?sa=i&url=https%3A%2F%2Futsports.com%2F&psig=AOvVaw1J8HeHdiCArQhPGq77x8ZT&ust=1591734818176000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCICU07WI8-kCFQAAAAAdAAAAABAD)