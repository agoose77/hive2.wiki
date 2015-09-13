To create a hive class from a builder function, simply import the hive library, and call a factory function

    import hive
    
    def builder(i, ex, args):
        pass

    MyHive = hive.hive("MyHive", builder)
