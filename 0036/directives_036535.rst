.. file-id: 36535
.. generated: 2025-11-06T03:45:07.665828Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_3.png
    :alt: icon
    :align: center
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.

.. separator: 8

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_18.png
    :align: left
    :width: 50%

    Demo figure.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_98.png
    :align: left
    :width: 480px

    Test only.

.. separator: 7

.. figure:: /images/fig_38.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 75%
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_70.png
    :align: center
    :width: 50%

    Test only.
.. code-block:: text

    console.log("hello")

.. separator: 10

.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 50%
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 50%
.. figure:: /images/fig_20.png
    :align: center
    :width: 50%

    Test only.
.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_40.png
    :align: right
    :width: 50%

    Test only.
.. figure:: /images/fig_94.png
    :align: left
    :width: 75%

    Performance case.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. XXX::
    option1: value
