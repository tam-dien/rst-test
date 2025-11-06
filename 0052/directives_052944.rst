.. file-id: 52944
.. generated: 2025-11-06T03:45:10.613427Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_53.png
    :align: right
    :width: 50%

    Performance case.

.. separator: 2

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 240px
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_13.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: json

    { "k": "v" }
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 240px

.. separator: 8

.. figure:: /images/fig_87.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 120px
.. figure:: /images/fig_26.png
    :align: right
    :width: 120px

    Performance case.
.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 240px
.. code-block:: yaml

    key: value

.. separator: 9

.. figure:: /images/fig_81.png
    :align: right
    :width: 50%

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_16.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.

.. separator: 7

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. no_such::
    option1: value
   bad_indent_option: oops
