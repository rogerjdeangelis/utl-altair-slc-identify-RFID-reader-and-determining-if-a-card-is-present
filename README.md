# utl-altair-slc-identify-RFID-reader-and-determining-if-a-card-is-present
Altair slc identify RFID reader and determines if a card is present
    %let pgm=utl-altair-slc-identify-RFID-reader-and-determining-if-a-card-is-present;

    %stop_submission;

    Altair slc identify RFID reader and determines if a card is present

    Too long to post here,see github
    [github](https://github.com/rogerjdeangelis/utl-altair-slc-identify-RFID-reader-and-determining-if-a-card-is-present)
    https://github.com/rogerjdeangelis/utl-altair-slc-identify-RFID-reader-and-determining-if-a-card-is-present

    [Siemens](https://support.industry.siemens.com/cs/document/109818275/which-rfid-readers-are-supported-with-pm-logon-?dti=0&lc=en-US)
    https://support.industry.siemens.com/cs/document/109818275

    Note: python is capable of reading data from a RFID reader, but I don't have a special sample card to try.

    I am using the RFID reader on my dell keyboard(slot) is used with comapany security cards.

    PROBLEM identify a connected RFID reader and determining if a card is present

      When there IS a card in the reader outputs

         Checking for available readers...
         Found reader: Dell Smart Card Reader Keyboard 0
         Card IS present in the reader!

      When there IS NO card in the reader outputs

         Checking for available readers...
         Found reader: Dell Smart Card Reader Keyboard 0
         No Card IS present in the reader!


    PREP NEED THESE (X64)

     https://aka.ms/vs/17/release/vs_BuildTools.exe
     pip install pyscard
     Microsoft Visual C++ 14.0 or greater

    Too lazy to demonstrate by connecting my keyboard to the Pasberry Pi.

    /*
     _ __  _ __ ___   ___ ___  ___ ___
    | `_ \| `__/ _ \ / __/ _ \/ __/ __|
    | |_) | | | (_) | (_|  __/\__ \__ \
    | .__/|_|  \___/ \___\___||___/___/
    |_|
    */

    options validvarname=v7;
    options set=PYTHONHOME "D:\\py314";
    proc python;
    submit;
    from smartcard.System import readers
    from smartcard.CardConnection import CardConnection
    import time

    print("Checking for available readers...")
    available_readers = readers()

    if len(available_readers) == 0:
        print("ERROR: No smart card readers found!")
    else:
        print(f"Found reader: {available_readers[0]}")

        # Try to connect to the reader
        reader = available_readers[0]

        try:
            # Create connection and attempt to connect to a card
            connection = reader.createConnection()
            connection.connect(CardConnection.T0_protocol | CardConnection.T1_protocol)

            # If we reach this point, a card is present
            print("Card IS present in the reader!")

        except Exception as e:
            # Check for typical "no card" messages and fall back
            error_msg = str(e).upper()
            if "SCARD_W_NO_SMARTCARD" in error_msg or "NO SMART CARD" in error_msg or "NO CARD" in error_msg:
                print("No Card IS present in the reader!")
            else:
                # In case of unexpected error, still show the original behavior
                print("No Card IS present in the reader!")
    endsubmit;
    run;

    /**************************************************************************************************************************/
    /*  When there IS a card in the reader outputs                                                                            */
    /*                                                                                                                        */
    /*     Checking for available readers...                                                                                  */
    /*     Found reader: Dell Smart Card Reader Keyboard 0                                                                    */
    /*     Card IS present in the reader!                                                                                     */
    /*                                                                                                                        */
    /*  When there IS NO card in the reader outputs                                                                           */
    /*                                                                                                                        */
    /*     Checking for available readers...                                                                                  */
    /*     Found reader: Dell Smart Card Reader Keyboard 0                                                                    */
    /*     No Card IS present in the reader!                                                                                  */
    /**************************************************************************************************************************/

    /*
    | | ___   __ _
    | |/ _ \ / _` |
    | | (_) | (_| |
    |_|\___/ \__, |
             |___/
    */

    1                                          Altair SLC          12:36 Friday, April 24, 2026

    NOTE: Copyright 2002-2025 World Programming, an Altair Company
    NOTE: Altair SLC 2026 (05.26.01.00.000758)
          Licensed to Roger DeAngelis
    NOTE: This session is executing on the X64_WIN11PRO platform and is running in 64 bit mode

    NOTE: AUTOEXEC processing beginning; file is C:\wpsoto\autoexec.sas
    NOTE: AUTOEXEC source line
    1       +  ï»¿ods _all_ close;
               ^
    ERROR: Expected a statement keyword : found "?"
    NOTE: Library workx assigned as follows:
          Engine:        SAS7BDAT
          Physical Name: d:\wpswrkx

    NOTE: Library slchelp assigned as follows:
          Engine:        WPD
          Physical Name: C:\Progra~1\Altair\SLC\2026\sashelp

    NOTE: Library worksas assigned as follows:
          Engine:        SAS7BDAT
          Physical Name: d:\worksas

    NOTE: Library workwpd assigned as follows:
          Engine:        WPD
          Physical Name: d:\workwpd


    LOG:  12:36:06
    NOTE: 1 record was written to file PRINT

    NOTE: The data step took :
          real time : 0.021
          cpu time  : 0.000


    NOTE: Format num2mis output
    NOTE: Format $chr2mis output
    NOTE: Procedure format step took :
          real time : 0.010
          cpu time  : 0.000


    NOTE: AUTOEXEC processing completed

    1          options validvarname=v7;
    2         options set=PYTHONHOME "D:\\py314";
    3         proc python;
    4         submit;
    5         from smartcard.System import readers
    6         from smartcard.CardConnection import CardConnection
    7         import time
    8
    9         print("Checking for available readers...")
    10        available_readers = readers()
    11
    12        if len(available_readers) == 0:
    13            print("ERROR: No smart card readers found!")
    14        else:
    15            print(f"Found reader: {available_readers[0]}")
    16
    17            # Try to connect to the reader
    18            reader = available_readers[0]
    19
    20            try:
    21                # Create connection and attempt to connect to a card
    22                connection = reader.createConnection()
    23                connection.connect(CardConnection.T0_protocol | CardConnection.T1_protocol)
    24
    25                # If we reach this point, a card is present
    26                print("Card IS present in the reader!")
    27
    28            except Exception as e:
    29                # Check for typical "no card" messages and fall back
    30                error_msg = str(e).upper()
    31                if "SCARD_W_NO_SMARTCARD" in error_msg or "NO SMART CARD" in error_msg or "NO CARD" in error_msg:
    32                    print("No Card IS present in the reader!")
    33                else:
    34                    # In case of unexpected error, still show the original behavior
    35                    print("No Card IS present in the reader!")
    36        endsubmit;

    NOTE: Submitting statements to Python:


    37        run;
    NOTE: Procedure python step took :
          real time : 0.737
          cpu time  : 0.015


    ERROR: Error printed on page 1

    NOTE: Submitted statements took :
          real time : 0.820
          cpu time  : 0.062

    /*              _
      ___ _ __   __| |
     / _ \ `_ \ / _` |
    |  __/ | | | (_| |
     \___|_| |_|\__,_|

    */
