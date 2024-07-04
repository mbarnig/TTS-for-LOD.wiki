### 1. Ancient Script Modifications
My ancient python script to train a multilingual lb-fr-de-en-pt model is saved in my repository [Multilingual TTS](https://github.com/mbarnig/Multilingual-TTS/blob/main/scripts/train_vits_tts-mb.py).    
The following changes have been done :  
```    
output_path = "D:\\lb-de-fr-en-pt-12800-TTS-CORPUS\\output\\"
mailabs_path = "D:\\lb-de-fr-en-pt-12800-TTS-CORPUS\\mailabs\\**"

BaseDatasetConfig(name="mailabs", --->>>  BaseDatasetConfig(formatter="mailabs",   

run_name="vits_multilingual-lod",
```      

### 2. Error unbalanced paranthesis
```      
Traceback (most recent call last):
  File "D:\NEWTTS\TTS\train_vits_tts-mb.py", line 189, in <module>
    train_samples, eval_samples = load_tts_samples(
                                  ^^^^^^^^^^^^^^^^^
  File "D:\NEWTTS\TTS\TTS\tts\datasets\__init__.py", line 120, in load_tts_samples
    meta_data_train = formatter(root_path, meta_file_train, ignored_speakers=ignored_speakers)
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\NEWTTS\TTS\TTS\tts\datasets\formatters.py", line 148, in mailabs
    speaker_regex = re.compile(f"by_book{os.sep}(male|female){os.sep}(?P<speaker_name>[^{os.sep}]+){os.sep}")
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\re\__init__.py", line 227, in compile
    return _compile(pattern, flags)
           ^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\re\__init__.py", line 294, in _compile
    p = _compiler.compile(pattern, flags)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\re\_compiler.py", line 743, in compile
    p = _parser.parse(p, flags)
        ^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\re\_parser.py", line 985, in parse
    raise source.error("unbalanced parenthesis")
re.error: unbalanced parenthesis at position 20
```
Reason : regex error  in Windows :   
`speaker_regex = re.compile(f"by_book{os.sep}(male|female){os.sep}(?P<speaker_name>[^{os.sep}]+){os.sep}")`  
------------>>>>>>>>>>>>             
`speaker_regex = re.compile(r"by_book\\(male|female)\\(?P<speaker_name>[^\\]+)\\")`    

