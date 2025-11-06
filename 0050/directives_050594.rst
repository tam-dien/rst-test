.. file-id: 50594
.. generated: 2025-11-06T03:45:10.225949Z

Directive Stress Suite
======================

.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: python

    print('hello')
.. note::

    Fusce nec tellus sed augue semper porta.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. code-block:: bash

    echo hello
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 75%

.. separator: 8

.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 75%
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 8

.. figure:: /images/fig_63.png
    :align: right
    :width: 50%

    Demo figure.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_11.png
    :align: right
    :width: 75%

    Caption with *emphasis*.

.. separator: 5

.. code-block:: python

    print('hello')
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_89.png
    :align: left
    :width: 120px

    Demo figure.
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 480px
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_81.png
    :align: left
    :width: 75%

    Demo figure.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 5

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. code-block:: json

    { "k": "v" }
.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 480px
.. code-block:: text

    console.log("hello")

