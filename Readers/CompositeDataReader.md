The composite data reader enables to compose deserialization and transformation of supporting readers
(currently: [CNTK Text Format Reader](./CNTKTextFormat-Reader), [[Image reader]], and [[ExperimentalHTKMLF
Reader]]).
It is implicitly being used if the reader configuration section

  * [UCI Fast Reader (deprecated)](./UCI-Fast-Reader)

TODO

    bool frameMode = config(L"frameMode", false);
    bool truncated = config(L"truncated", false);
        m_truncationLength = config(L"truncationLength", 0);

    m_precision = config("precision", "float");

        bool cleanse = config(L"checkData", true);
    int verbosity = config(L"verbosity", 0);
    bool randomize = config(L"randomize", false);

    bool multiThreadedDeserialization = config(L"multiThreadedDeserialization", false);
        size_t randomizationWindow = config(L"randomizationWindow", requestDataSize);
        bool useLegacyRandomization = config(L"useLegacyRandomization", false);
        readerConfig(L"deserializers", ConfigParameters::Array(argvector<ConfigValue>(vector<ConfigValue> {})));
    std::string deserializerModule = deserializerConfig("module");
    std::wstring deserializerType = deserializerConfig("type");

    std::string defaultModule = deserializerConfig("module");
    argvector<ConfigParameters> inputs = deserializerConfig("input");
auto inputSections = TryGetSectionsWithParameter(inputs[i], "transforms");

# Examples

* These end-to-end tests:
* https://github.com/Microsoft/CNTK/tree/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance
* https://github.com/Microsoft/CNTK/tree/master/Tests/EndToEndTests/Image/AlexNet
* And these unit tests:
* https://github.com/Microsoft/CNTK/blob/master/Tests/UnitTests/ReaderTests/Config/ImageAndTextReaderSimple_Config.cntk
* https://github.com/Microsoft/CNTK/blob/master/Tests/UnitTests/ReaderTests/Config/CNTKTextFormatReader/dense.cntk

# TODOs
* Corpus
* Corpus comment in example
* Describe which deserializers are exposed through which module.
