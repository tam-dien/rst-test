.. file-id: 35916
.. generated: 2025-11-06T03:45:07.560078Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_92.png
    :align: center
    :width: 240px

    Caption with *emphasis*.

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_19.png
    :align: center
    :width: 50%

    Sample caption.
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 1

.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 75%
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: bash

    echo hello
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_20.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 50%
.. code-block:: yaml

    key: value
