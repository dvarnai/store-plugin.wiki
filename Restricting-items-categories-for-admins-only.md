You can restrict items and even whole categories by simply adding the **"flag"** attribute to them.

For example:

    "My restricted category"
    {
        "flag" "b"
        "A restricted item inside a restricted category"
        {
            "flag" "d"
            ...
        }
    }