.. file-id: 12771
.. generated: 2025-11-06T03:45:03.277497Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_25.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 75%

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_11.png
    :align: left
    :width: 75%

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello

.. separator: 8

.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. code-block:: json

    { "k": "v" }
.. admonition:: Note

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_41.png
    :align: left
    :width: 50%

    Demo figure.
.. figure:: /images/fig_55.png
    :align: center
    :width: 75%

    Caption with *emphasis*.

.. separator: 9

.. figure:: /images/fig_29.png
    :align: right
    :width: 75%

    Sample caption.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_62.png
    :align: left
    :width: 50%

    Sample caption.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_27.png
    :align: left
