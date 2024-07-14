# Documentation

## class `setup`

```python
setup(paths = dict: {str: paths}, encode: str = 'utf-8', newline: str = '')
```

- `paths` _dict_ : A dictionary from setup loads file. __EX :__ `{'file_1': 'directory/myfile_1.json', ...}` 
- `encode` _str_ : The encoding file to load and write data. __Delault :__ `'utf-8'`
- `newline` _str_ : The newline for load and write data. __Default :__ `''`


### def write():

- A simple function to write __all files__ from data after setup the class `setup`.
Ex: 

```python
#setup `setup` class... --> name = myfile
#data = {'key_1': True, 'key_2': 123, 'key_3': {'subkey_1': None}}

datas = data.myfile

#update data
datas.key_1 = False
datas.key_3.subkey_1 = [1, 2, 3]

print(datas)
#output : {'key_1': False, 'key_2': 123, 'key_3': {'subkey_1': [1, 2, 3]}}
```
```python
#write in files

data.write()

#before writing in file : {'key_1': True, 'key_2': 123, 'key_3': {'subkey_1': None}}

#after writing in file : {'key_1': False, 'key_2': 123, 'key_3': {'subkey_1': [1, 2, 3]}}

'''It's saved in json files'''

```