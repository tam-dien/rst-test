.. file-id: 19148
.. generated: 2025-11-06T03:45:04.471146Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 10

.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_42.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 120px
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. figure:: /images/fig_44.png
    :align: left
    :width: 75%

    Demo figure.
.. code-block:: text

    console.log("hello")

.. separator: 3

.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_60.png
    :align: right
    :width: 50%

    Caption with *emphasis*.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. figure:: /images/fig_74.png
    :align: right
    :width: 50%

    Sample caption.

.. separator: 2

.. figure:: /images/fig_39.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 50%
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_68.png
    :align: center
    :width: 50%

    Performance case.
.. figure:: /images/fig_88.png
    :align: right
    :width: 480px

    Performance case.
.. admonition:: Important

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_1.png
    :alt: example
