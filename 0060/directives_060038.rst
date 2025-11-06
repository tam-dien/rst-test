.. file-id: 60038
.. generated: 2025-11-06T03:45:12.204243Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.

.. separator: 7

.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 120px
.. code-block:: python

    print('hello')
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 240px
.. figure:: /images/fig_48.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. code-block:: text

    console.log("hello")

.. separator: 7

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: bash

    echo hello
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 8

.. figure:: /images/fig_34.png
    :align: center
    :width: 75%

    Demo figure.

.. separator: 5

.. figure:: /images/fig_77.png
    :align: right
    :width: 120px

    Performance case.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 120px
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 4

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. code-block:: yaml

    key: value

.. separator: 5

.. code-block:: python

    print('hello')

.. separator: 8

.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
