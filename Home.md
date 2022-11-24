Welcome to the mzxml-glucosinolate-analyser wiki!

# notes

## conversion mzXML -< mzML
```
docker run -it --rm -v $(pwd)/mzxml-analyser-test/src/test/resources:/data chambm/pwiz-skyline-i-agree-to-the-vendor-licenses wine msconvert /data/20181018-0>
```

## isotope patterns
Feature finding algorithm for detection of isotope patterns in HPLC mass spectrometry data.
https://github.com/fickludd/dinosaur

