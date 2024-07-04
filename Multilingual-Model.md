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

### 3. Error mutagen.wave.error
```    
 ! Run is kept in D:\lb-de-fr-en-pt-12800-TTS-CORPUS\output\vits_multilingual-lod-July-04-2024_11+27AM-dbf1a08a
Traceback (most recent call last):
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 185, in wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 156, in wrapper
    return func(self, h, *args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\id3\_file.py", line 169, in load
    data = read_full(fileobj, self.size - 10)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 657, in read_full
    raise IOError
OSError

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\wave.py", line 200, in load
    self.tags = _WaveID3(fileobj, **kwargs)
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\id3\_file.py", line 76, in __init__
    super(ID3, self).__init__(*args, **kwargs)
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\id3\_tags.py", line 175, in __init__
    super(ID3Tags, self).__init__(*args, **kwargs)
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 534, in __init__
    super(DictProxy, self).__init__(*args, **kwargs)
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_tags.py", line 110, in __init__
    self.load(*args, **kwargs)
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 189, in wrapper
    reraise(exc_dest, err, sys.exc_info()[2])
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 43, in reraise
    raise tp(value).with_traceback(tb)
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 185, in wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 156, in wrapper
    return func(self, h, *args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\id3\_file.py", line 169, in load
    data = read_full(fileobj, self.size - 10)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 657, in read_full
    raise IOError
mutagen.id3._util.error

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\trainer\trainer.py", line 1833, in fit
    self._fit()
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\trainer\trainer.py", line 1785, in _fit
    self.train_epoch()
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\trainer\trainer.py", line 1483, in train_epoch
    self.train_loader = self.get_train_dataloader(
                        ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\trainer\trainer.py", line 949, in get_train_dataloader
    return self._get_loader(
           ^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\trainer\trainer.py", line 909, in _get_loader
    loader = model.get_data_loader(
             ^^^^^^^^^^^^^^^^^^^^^^
  File "D:\NEWTTS\TTS\TTS\tts\models\vits.py", line 1631, in get_data_loader
    dataset.preprocess_samples()
  File "D:\NEWTTS\TTS\TTS\tts\datasets\dataset.py", line 359, in preprocess_samples
    samples = self._compute_lengths(self.samples)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\NEWTTS\TTS\TTS\tts\datasets\dataset.py", line 311, in _compute_lengths
    audio_length = get_audio_size(item["audio_file"])
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\NEWTTS\TTS\TTS\tts\datasets\dataset.py", line 53, in get_audio_size
    audio_info = mutagen.File(audiopath).info
                 ^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 164, in wrapper_func
    return func(h, *args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_file.py", line 302, in File
    return Kind(fileobj, filename=filething.filename)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_file.py", line 48, in __init__
    self.load(*args, **kwargs)
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 185, in wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\_util.py", line 156, in wrapper
    return func(self, h, *args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Marco BARNIG\AppData\Local\Programs\Python\Python311\Lib\site-packages\mutagen\wave.py", line 204, in load
    raise error(e)
mutagen.wave.error
```    
The error doesn't happen when I use only the english files.   
The following function works as expected :     
```python
def get_audio_size(audiopath):
    extension = audiopath.rpartition(".")[-1].lower()
    print("****************** extension *******************" + str(extension))
    if extension not in {"mp3", "wav", "flac"}:
        raise RuntimeError(f"The audio format {extension} is not supported, please convert the audio files to mp3, flac, or wav format!")

    audio_info = mutagen.File(audiopath).info
    print("***************** audio_info ***************" + str(audio_info) + " : " + str(audio_info.length) + " : " + str(audio_info.sample_rate))
    return int(audio_info.length * audio_info.sample_rate)
```
As a first workaround I disabled the error check in the functions `mutagen\_util.py` and `mutagen\wave.py` : 

mutagen\\_util.py :      
```python
def read_full(fileobj, size: int) -> None:
    """Like fileobj.read but raises IOError if not all requested data is
    returned.

    If you want to distinguish IOError and the EOS case, better handle
    the error yourself instead of using this.

    Args:
        fileobj (fileobj)
        size (int): amount of bytes to read
    Raises:
        IOError: In case read fails or not enough data is read
    """

    if size < 0:
        raise ValueError("size must not be negative")

    data = fileobj.read(size)
    # if len(data) != size:
        # raise IOError
    return data
```
mutagen\wave.py           
```python
def load(self, filething, **kwargs):
        """Load stream and tag information from a file."""

        fileobj = filething.fileobj
        self.info = WaveStreamInfo(fileobj)
        fileobj.seek(0, 0)

        try:
            self.tags = _WaveID3(fileobj, **kwargs)
        except ID3NoHeaderError:
            self.tags = None
        # except ID3Error as e:
            # raise error(e)
        else:
            self.tags.filename = self.filename
```
### 4. Error  channels
`RuntimeError: Given groups=1, weight of size [196, 196, 1], expected input[1, 192, 343] to have 196 channels, but got 192 channels instead` 





