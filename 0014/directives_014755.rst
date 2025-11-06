.. file-id: 14755
.. generated: 2025-11-06T03:45:03.624813Z

Directive Stress Suite
======================

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. code-block:: json

    { "k": "v" }

.. separator: 1

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_3.png
    :alt: icon
    :align: center
    :width: 120px
.. code-block:: text

    console.log("hello")
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 50%
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 8

.. code-block:: toml

    a = 1
b = 2
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 75%
.. figure:: /images/fig_14.png
    :align: center
    :width: 50%

    Demo figure.
.. code-block:: text

    console.log("hello")

.. separator: 5

.. figure:: /images/fig_11.png
    :align: right
    :width: 480px

    Test only.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. figure:: /images/fig_78.png
    :align: right
    :width: 480px

    Demo figure.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_17.png
    :align: right
    :width: 50%

    Performance case.

.. separator: 7
